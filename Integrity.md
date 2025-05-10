## Integrity vs Confidentiality

These principles for Information come from the CIA triad:
> C -> Confidentiality <br>
> I -> Integrity,<br>
> A -> Availability

We will be discussing only Integrity and Confidentiality due to the BPSEC implementations having designated Integrity(BIB) and Confidentiality(BCB). 
For more information on all 3 check out this article: https://www.fortinet.com/resources/cyberglossary/cia-triad

A quick comparison on Integrity and Confidentiality. 

Integrity is making sure the data has not been altered from the point of source to destination and Confidentiality is hiding the data entirely from unauthorized users.

## BPSec Config

BPSec is security service for DTN Bundle Protocol that is built in to work with Bundle Blocks. The way that the BP bundles are represented are by using blocks, and there are 3 main block sections in a bundle, Primary, Payload, and Extension. 

Primary Block: Contains Identification and Routing Information <br>
Payload Block: Contains Application Data <br>
Extension Block: Can carry a variety of data that may augment or annotate the payload or that otherwise provide information necessary for the proper processing of a bundle along a path. 

                           Block in Bundle                ID
             +==========================================+====+
             |               Primary Block              | B1 |
             +------------------------------------------+----+
             |               Payload  Block             | B2 |
             +------------------------------------------+----+
             |               Extension Block            | B3 |
             +------------------------------------------+----+

The Extension Blocks do have a wide variety of uses, one of these uses is BPSec. In these extension blocks you are able to add BIB(Bundle Integrity Block) blocks and BCB(Bundle Confidentiality Block) blocks. The way that these BPSec blocks work are by targeting specific block Ids whether to apply Integrity or Confidentiality. As shown in the example below the BIB(B2) block applies integrity to B1,B5, and B6 Blocks. The BCB(B3) block applies confidentiality to the B4 block. 

                           Block in Bundle                ID
             +==========================================+====+
             |              Primary Block               | B1 |
             +------------------------------------------+----+
             |                    BIB                   | B2 |
             |   OP(bib-integrity, targets = B1, B5, B6)|    |
             +------------------------------------------+----+
             |                    BCB                   | B3 |
             |    OP(bcb-confidentiality, target = B4)  |    |
             +------------------------------------------+----+
             |       Extension Block (encrypted)        | B4 |
             +------------------------------------------+----+
             |              Extension Block             | B5 |
             +------------------------------------------+----+
             |               Payload Block              | B6 |
             +------------------------------------------+----+

This is a brief summary of BPSec and their security blocks for more information check out:
https://datatracker.ietf.org/doc/rfc9172/


For our current prototype we had configured Bundles to only implement BIB as opposed to both BIB and BCB. 

The Bib extension Block will be added to the source node which will the local Gateway in this case, from here the configurations will have the relay nodes without checking the BIB block, only the destination node will work as the security acceptor and check for Integrity of the Bundle. 

                     Source Node                    Relay Node                   Destination Node
                 +================+             +================+               +================+
                 | Primary Block  |             | Primary Block  |               | Primary Block  |
                 +----------------+             +----------------+               +----------------+
                 | Payload Block  |---------->  | Payload Block  | ------------> | Payload Block  |  
                 +----------------+             +----------------+               +----------------+
                 | BIB  Block     |             | BIB Block      |               | BIB Block      |
                 +----------------+             +----------------+               +----------------+
                 BIB Added to Bundle              BIB unchecked                   Security Acceptor
                                                                                     BIB Checked

These configurations are made by first loading a 32-bit HMAC into the ionsecrc ION executable, after this is loaded to the ionsecadmin database we will then run all the configurations in a file similar to Json into the bpsecadmin. From here the policies will be set in compliance with our design, the BPSec configuration file when finished will be found in the loopback.rc file of the code.