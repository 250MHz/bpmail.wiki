Welcome to the bpmail wiki!

## Scott johnson Drafts

## How Emails Work

There are three key components needed for emails to work. These components consist of the Message User Agent (MUA) which reads, composes, and sends messages. Next is the Mail Transfer  Agent (MTA) which forwards emails toward a domain. Lastly is the Mail Delivery Agent (MDA) which stores messages in the mailbox. Given these brief descriptions, the process begins with the MUA sending an email to a Message Submission Agent (MSA), which will then queue and authenticate it for the MTA. From there, the email is forwarded to an MDA for its final delivery.




## How DTNs Work

Delay/Disruption Tolerant Networks (DTNs) are designed to reliably transmit data even in environments with frequent interruptions, long delays, or limited connectivity. Unlike traditional networking protocols that assume a stable end-to-end path, DTNs tolerate high latency and intermittent links by using a store-and-forward approach. In this model, data is temporarily buffered at intermediate nodes and held until a viable path becomes available. This enables communication in challenging environments such as deep space, remote rural areas, or disaster zones, where continuous connectivity cannot be guaranteed.