bpmail depends on proper mail servers to provide data for input and to process bpmail's output. As of May 2, 2025, bpmail is a rudimentary tool that can only work with other processes through standard input and standard output.

> [!WARNING]
> bpmail relies on the underlying data to maintain envelope information. A message that's being sent to another world because of Cc or Bcc is unlikely to be delivered at the receiving end.\
> MTAs like Exim have a "batch SMTP" option which does maintain envelope information and should be used by both sending and receiving nodes.

## Contents
* [ION](#ion)
  * [DTPC](#dtpc)
  * [BPSec](#bpsec)
* [MX records](#mx-records)
* [Exim](#exim)
* [Postfix](#postfix)

## ION
### DTPC
Since bpmail always sends and receives with DTPC, ION needs to be configured with DTPC.

dtpcadmin(1) is the interface to administrate DTPC operations for an ION node. DTPC must be initialized (`1` command) and the DTPC clock and daemon must be running (`s` command). At least one DTPC profile must be added (`a profile` command) if bpmail is used for sending data. See dtpcrc(5) for the formats and effects of these DTPC management commands. 

A transmission profile's configuration depends on the capabilities of a link in a production environment. If the node has multiple peers that will be receiving bpmail data, then separate profiles for each link may be warranted. A real-world DTPC configuration requires domain knowledge on the network's conditions and an understanding of how DTPC works. For more information on the latter, see [doi:10.1016/j.bjp.2013.11.003](https://doi.org/10.1016/j.bjp.2013.11.003).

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

## Exim


## Postfix