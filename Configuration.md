bpmail depends on proper mail servers to provide data for input and to process bpmail's output. As of May 2, 2025, bpmail is a rudimentary tool that can only work with other processes through standard input and standard output.

> [!WARNING]
> bpmail relies on the underlying data to maintain envelope information. A message that's being sent to another world because of Cc or Bcc is unlikely to be delivered at the receiving end.\
> MTAs like Exim have a "batch SMTP" option which does maintain envelope information and should be used by both sending and receiving nodes.

## Contents
* [ION](#ion)
  * [DTPC](#dtpc)
  * [BPSec](#bpsec)
* [MX records](#mx-records)
* [MTA configuration](#mta-configuration) 
  * [Exim](#exim)
  * [Postfix](#postfix)

## ION
### DTPC
Since bpmail always sends and receives with DTPC, ION needs to be configured with DTPC.

dtpcadmin(1) is the interface to administrate DTPC operations for an ION node. DTPC must be initialized (`1` command) and the DTPC clock and daemon must be running (`s` command). At least one DTPC profile must be added (`a profile` command) if bpmail is used for sending data. See dtpcrc(5) for the formats and effects of these DTPC management commands. 

A transmission profile's configuration depends on the capabilities of a link in a production environment. If the node has multiple peers that will be receiving bpmail data, then separate profiles for each link may be warranted. A real-world DTPC configuration requires domain knowledge on the network's conditions and an understanding of how DTPC works. For more information on the latter, see [doi:10.1016/j.bjp.2013.11.003](https://doi.org/10.1016/j.bjp.2013.11.003).

> [!NOTE]
> Due to bpmail's rudimentary architecture, a duplex link between two nodes running bpmail requires using different DTPC topics for each sender.

### BPSec
A real-world security configuration for ION requires understanding BPSec (see [RFC 9172](https://www.rfc-editor.org/info/rfc9172)) and how to configure it (see [`Security_Policy_User_Manual.docx`](https://github.com/nasa-jpl/ION-DTN/blob/current/Security_Policy_User_Manual.docx) in the root of the ION source tree). bpmail relies on bpmail senders and bpmail receivers trusting each other. At the minimum, authenticity should be guaranteed by using BIBs to protect the primary block and primary block.

> [!IMPORTANT]
> Wile BPSec provides the mechanism for implementing trust, whether a node should be trusted to gateway mail is an unsolved problem.

## MX records
Scott Johnson's interplanetary DNS design means that the MX record for the recipient's off-world domain (e.g., a .mars TLD) points to the sending gateway running bpmail. At the other world, the MX record for the message sender's domain points to the receiving gateway running bpmail.

For example, suppose `alice@example.com` is sending a message to `bob@example.mars`. 

On Earth, `example.mars` has a MX record pointing to a sending gateway. The MTA on the sending gateway locally delivers messages intended for `example.mars` to bpmailsend(1). 

On Mars, `example.com` has a MX record pointing to a receiving gateway. bpmailrecv(1) receives the data from bpmailsend(1) and submits the message into its local SMTP environment.

The same idea applies when sending from Mars to Earth. In summary, for Alice and Bob to have duplex communication, there should be four MX records.

On Earth:
| Domain | TTL | Class | Type | Priority | Host |
| --- | --- | --- | --- | --- | --- |
| example.com. | 1936 | IN | MX | 10  | _name that maps to A record for example.com mail server_ |
| example.mars. | 1936 | IN | MX | 10  | _name that maps to A record for bpmail gateway_ |

On Mars:
| Domain | TTL | Class | Type | Priority | Host |
| --- | --- | --- | --- | --- | --- |
| example.com. | 1936 | IN | MX | 10  | _name that maps to A record for receiving gateway_|
| example.mars. | 1936 | IN | MX | 10  | _name that maps to A record for example.mars mail server_ |

## MTA configuration
Expanding on the Alice and Bob case described in [MX records](#mx-records), the following sections use the following assumptions:
* Earth node number is 1
* Mars node number is 2
* Earth node sends with DTPC topic ID 10
* Mars node sends with DTPC topic ID 20
* Both nodes have a DTPC transmission profile with profile ID 34
* The IPN record verification feature is not used

### Exim
> [!NOTE]
> The section assumes that Exim's batch SMTP mode is used.

The sending and receiving gateways are both using Exim as their MTA.

When handling SMTP transactions from another MTA, the idea is to add a router that accepts messages for the off-world domain which uses a transport that pipes data to bpmailsend(1).

On Earth, define a `bpmail_pipe` transport:
```
bpmail_pipe:
  debug_print = "T: bpmail_pipe for $local_part@$domain"
  driver = pipe
  command = "/path/to/bpmailsend -t 1 34 ipn:2.129"
  use_bsmtp = true
```

Define a router that uses the transport:
```
bpmail:
  driver = accept
  domains = example.mars
  transport = bpmail_pipe
```

The Mars configuration is the same except for different parameters to bpmailsend(1) in the transport:
```diff
-  command = "bpmailsend -t 1 34 ipn:2.129"
+  command = "bpmailsend -t 2 34 ipn:1.129"
```
And a different `domains` value in the router:
```diff
-  domains = example.mars
+  domains = example.com
```

Receiving from Earth on Mars with bpmailrecv(1) and submitting to the local SMTP environment can be done with a shell script:
```sh
#!/bin/sh

while true
do
    bpmailrecv="$(bpmailrecv --allow-invalid-mime -t 1)"
    echo "$bpmailrecv" | exim -v -bS
    unset bpmailrecv
done
```
To receive from Mars on Earth, change the topic ID:
```diff
-    bpmailrecv="$(bpmailrecv --allow-invalid-mime -t 1)"
+    bpmailrecv="$(bpmailrecv --allow-invalid-mime -t 2)"
```

> [!NOTE]
> When using batch SMTP, bpmailrecv(1) needs the `--allow-invalid-mime` option or else it will reject the incoming data.

bpmail does not perform any logging, but the script does output messages about SMTP connections and dialogues to standard error because of Exim's `-v` option.

### Postfix
> [!CAUTION]
> This section **contains unverified information**. Please help improve this section by verifying the configuration.
> <!-- Remove this alert when the section has been verified -->

> [!WARNING]
> bpmail relies on the MTA to provide batch SMTP generation / processing which Postfix does not do. Messages given to bpmail because of Cc or Bcc recipients will not be properly submitted.

At a sending gateway, the overall goal is to have mail destined for an off-world domain be given to bpmailsend(1). There are numerous ways to achieve this with Postfix, so this section is only describing one possible configuration.

On the Earth gateway, define a pipe(8) based mail delivery transport for delivery via BP:
```
/etc/postfix/master.cf:
    bp        unix  -       n       n       -       -       pipe
      flags=ODR user=bpmail argv=/path/to/bpmailsend -t 1 34 ${nexthop}
```
This runs bpmailsend(1) after replacing $nexthop with the next-hop hostname (the Mars gateway EID). This assumes that there is a user with the "bpmail" username which has privileges to use bpmailsend(1).

Specify that mail for the off-world domain should be delivered via BP to a specific EID in a transport(5) table:
```
/etc/postfix/transport:
    example.mars     bp:ipn:2.129 
```
* Execute `postmap /etc/postfix/transport` whenever the `transport` file is changed.

Enable `transport` table lookups:
```
/etc/postfix/main.cf:
    transport_maps = hash:/etc/postfix/transport
```

The configuration at the Mars gateway changes the DTPC topic ID and the transport(5) table entry:
```diff
/etc/postfix/master.cf:
    bp        unix  -       n       n       -       -       pipe
-      flags=ODR user=bpmail argv=/path/to/bpmailsend -t 1 34 ${nexthop}
+      flags=ODR user=bpmail argv=/path/to/bpmailsend -t 2 34 ${nexthop}

/etc/postfix/transport:
-    example.mars     bp:ipn:2.129 
+    example.com      bp:ipn:1.129 
```

<!-- This doesn't scale well. Even if bpmail was rewritten to use a single topic ID for sending and receiving, if there are multiple outgoing links, you'd probably have different profile IDs. Maybe include that in the transport(5) table? -->

Since this configuration just sends MIME messages with bpmail, bpmailrecv(1) does not have to output to Postfix just because the sender used Postfix. However, if Postfix is already the MTA at the receiving gateway, then it's likely desired that Postfix will also handle receiving from bpmailrecv(1). Receiving from Earth at the Mars gateway can be handled with a shell script using sendmail(1):
```sh
#!/bin/sh

while true
do
    bpmailrecv="$(bpmailrecv --no-verify-ipn -t 1)"
    echo "$bpmailrecv" | sendmail -t
    unset bpmailrecv
done
```
To receive from Mars on Earth, change the topic ID:
```diff
-    bpmailrecv="$(bpmailrecv --no-verify-ipn -t 1)"
+    bpmailrecv="$(bpmailrecv --no-verify-ipn -t 2)"
```

> [!NOTE]
> If IPN records are not available in a world, then the `--no-verify-ipn` option should be used. Otherwise, bpmailrecv(1) will reject all messages.







