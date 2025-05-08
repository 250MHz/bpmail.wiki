bpmail depends on proper mail servers to provide data for input and to process bpmail's output. As of May 2, 2025, bpmail is a rudimentary tool that can only work with other processes through standard input and standard output.

> [!WARNING]
> bpmail relies on the underlying data to maintain envelope information. A message that's being sent to another world because of Cc or Bcc is unlikely to be delivered at the receiving end.\
> MTAs like Exim have a "batch SMTP" option which does maintain envelope information and should be used by both sending and receiving nodes.

## Contents
* [ION](#ion)
  * [DTPC](#dtpc)
  * [BPSec](#bpsec)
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

## Exim


## Postfix