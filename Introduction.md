bpmail is a part of a wider effort to enable traditional Internet applications to transparently work between environments which cannot viably be connected with TCP/IP. Understanding what bpmail needs to do and how it does its task requires understanding delay-tolerant networking, email, and DNS. This page provides a cursory introduction to these topics with enough information to understand bpmail.

## Contents
* [Delay-tolerant networking](#delay-tolerant-networking)
* [Email](#email)
  * [Overview](#overview)
  * [Gateway considerations](#gateway-considerations)
* [DNS](#dns)
  * [Additional interactions between email and DNS](#additional-interactions-between-email-and-dns)
* [Outstanding issues](#outstanding-issues)

## Delay-tolerant networking
Deep space communication is characterized by significant signal attenuation, oversubscribed links, highly variable delays, and punctuated connectivity. Traditional protocols of the TCP/IP suite which rely on continuous end-to-end paths with brief and statistically predictable round-trip times to be interactive are unworkable or impractical in this environment.

To enable networking in this environment, the DTN architecture was created [[RFC4838](https://www.rfc-editor.org/info/rfc4838)]; the most common implementation of this architecture is the Bundle Protocol (BP) suite (see [RFC 9171](https://www.rfc-editor.org/info/rfc9171)). The Interplanetary Networking Special Interest Group (IPNSIG) produced a [Solar System Internet Architecture and Governance report](https://drive.google.com/file/d/1anMcVEqXjNtk5gdo_qce28SowusXKkfi/view) which recommends that the "BP suite should be the basis for all communications that might have to traverse paths that the IP protocol suite cannot support," so bpmail assumes that interplanetary links will always be over BP.

However, the TCP/IP suite is still viable for communication locally on a world. Per Section 4.4 and Appendix B of the IPNSIG report, it's recommended to extend IP-based applications with application layer gateways — gateways at networks' edges are responsible for encapsulating an IP application payload into a bundle and implementing the application in a delay-tolerant fashion over BP.

The Solar System Internet (SSI) is also planned to evolve from the current space agency-led, point-to-point architecture to a system of interconnected commercialized networks with numerous end users. Pair this with the use of the TCP/IP suite for local communications and we have a vision of discrete worlds of IP internetworks (each of which may be as complex as the Earth's Internet) connected via BP networks. Each of these islands may have email services, and email in the SSI must enable users from one island to transparently send and receive mail from users on other islands.

## Email
### Overview
Email is considerably more complicated than what is presented in this section. For a thorough and accessible treatment, the [Explained from First Principles article on email](https://explained-from-first-principles.com/email/) is recommended.

The modern email architecture is described in [RFC 5598](https://www.rfc-editor.org/info/rfc5598). It roughly involves five entities: 
1. **Message user agents (MUA):** a client that can read messages from a message store, compose messages, and send messages to a message submission agent.
2. **Message submission agents (MSA):** authenticates MUAs and queues mail to be relayed by a mail transfer agent.
3. **Message transfer agents (MTA):** relays submitted emails to another MTA in the direction of the recipient's mail delivery agent. If the MTA is responsible for the domain name of the email address of the recipient, then the MTA forwards the email to a mail delivery agent.
4. **Message delivery agents (MDA):** receives emails from an MTA and stores it in recipients' mailboxes or message stores. 
5. **Message stores (MS):** stores a MUA's messages.

Note that the boundaries between these entities are fuzzy. RFC 5598 divides these entities further and most descriptions simplify the architecture to three entities: MUA, MTA (subsuming MSA), and MDA (subsuming MS).

Usually, the responsibilities of the MSA, MTA, MDA, and MS are handled remotely at a server and the MUA is considered the local client. While this is not always true, it's easier to conceptualize the email entities like this when learning about email for the first time, so this page also makes this assumption.

Below is an adapted diagram from the [Explained from First Principles article about email](https://explained-from-first-principles.com/email/#official-architecture) to help visualize how these entities work together.
![Diagram showing the submission, relay, and access stages of email and how MUA, MSA, MTA, MDA, and MS play a role throughout these stages.](https://github.com/user-attachments/assets/091b3d6c-4b38-4e32-a1d2-956d27c5f82a)

<!-- TODO: replace this with ASCII art -->

The email process involves three general stages:
1. **Submission:** the sender submits a message a mail server.
2. **Relay:** the message is relayed between mail servers until it arrives at its destination.
3. **Access:** the recipient can access their mailbox to read the message.

#### Example
Suppose Alice who has the email address `alice@example.com` wants to send a message to Bob who has the address `bob@example.org`.

On her computer, Alice opens her local mail client (MUA) and composes a message to Bob. When Alice sends the message, her client formats her message with the Internet Message Format (specified in [RFC 5322](https://www.rfc-editor.org/info/rfc5322)), and submits it to the `example.com` MSA.

After the `example.com` MSA accepts Alice's message, it queues her message to be handled by a MTA. During the relaying stage of email, a message hops from MTA to MTA until it arrives at its destination. In Alice's case, the final destination is Bob's MDA at the `example.org` mail server.

Relaying uses the Simple Mail Transport Protocol (SMTP) specified in [RFC 5321](https://www.rfc-editor.org/info/rfc5321). This is an application layer protocol that runs on top of TCP port 25. It's based on sessions whether the client sends commands and the server responds. Throughout a SMTP transaction during relaying, a MTA sends certain commands to send the message to the next MTA.

MTAs use DNS mail exchange (MX) records to know which MTA is the "next" MTA. Since Alice's message is addressed to `bob@example.org`, the `example.com` MTA will find the MX record for `example.org`. The value of MX records are names that map to A/AAAA records which have IPv4/IPv6 addresses as their values.

Putting it altogether: Alice's `example.com` MTA will use SMTP over TCP port 25 to relay her message to the IP address used by Bob's `example.org` MTA.

The `example.org` MTA realizes that the message is meant for Bob. There is not another MTA to relay the message to, so the MTA hands the message to a MDA which stores the message in Bob's MS.

Bob uses his MUA to access his MS and retrieve Alice's message using protocols like POP3 or IMAP.

### Gateway considerations
In between each of the email architecture's entities, there could be a deep space link. For example, a MUA on the Moon could try to access a MS on Earth, or a MUA on Earth could try to submit messages to a MSA on Mars.

The use case that bpmail focuses on is described in [Section 3.1.1 from I-D.johnson-dtn-interplanetary-smtp](https://datatracker.ietf.org/doc/draft-johnson-dtn-interplanetary-smtp/01/). Assume that there is an Internet on one world (like Earth) and an Internet on another world (like Mars). Both worlds fully support sending email between users in their own Internets, but IP does not connect the two networks; instead, they're connected via BP. Email originating from Earth addressed to a recipient on Mars will be directed to a gateway MTA that is responsible for sending mail to Mars. The gateway hands off the email to a bundle protocol agent (BPA) which packages the email into a bundle and sends it over a deep space link to the gateway on the Martian Internet that is responsible for accepting mail from Earth. This gateway parses the bundle payload and submits the message to a MSA, and the remaining delivery steps are regular interactions using IP.

Thus, bpmail's design is only concerned about gatewaying messages between worlds. This document does not cover the case where a user on Earth tries to access their mailbox on Mars via a retrieval protocol, or when the Earth user tries to submit a message to a MSA that is not reachable on the Earth's Internet. The only application layer protocol from the TCP/IP suite that needs to be adapted to BP is SMTP; standards for accessing mailboxes like POP3 and IMAP are out of scope.

#### SMTP
SMTP raises the first challenge. SMTP is a "chatty" protocol. A session is opened between sender and receiver. The receiver tells the sender what commands are available, and the sender uses commands and waits for a response from the receiver. Simply wrapping this session over bundles would be an inefficient use of the deep space link, so a non-interactive approach is needed here.

It is far more appropriate for the sending gateway to deliver the entire envelope at once. Following Marc Blanchet's strategy in [I-D.draft-blanchet-dtn-email-over-bp](https://datatracker.ietf.org/doc/html/draft-blanchet-dtn-email-over-bp-04), a simple and effective way to transfer the data needed to construct a new email on the other world is to send a batch SMTP object. The "application/batch-SMTP" MIME content type contains the client side of a SMTP or ESMTP transaction [[RFC2442](https://www.rfc-editor.org/info/rfc2442)]. A SMTP transaction is a series of SMTP commands starting with the MAIL command, a series of RCPT commands, and a DATA command. These are the commands needed to send an envelope. Thus, a batch SMTP object represents the commands that the MTA on the sending gateway would have sent to the mail server on the receiving gateway if the two servers weren't connected via a deep space link. The receiving BPA's responsibility is to extract the batch SMTP object from a bundle and interact with a mail server to queue the mail for delivery.

> [!NOTE]
> bpmail does not try to strictly conform to the application/batch-SMTP media type. RFC 2442 doesn't give examples of an application/batch-SMTP object. The only software that the bpmail authors are aware of that can generate and process "batch SMTP" is Exim, and Exim's source code and documentation does not seem to have ever mentioned RFC 2442. RFC 2442 is also labeled as "legacy" and is not endorsed by the IETF.

Gatewaying based on the SMTP envelope rather than the IMF message is crucial. If only the IMF message was delivered to the receiving gateway, the gateway would not know who the message is addressed to (viz., should we deliver to a user in the "To" header or the "Cc" header?) without a hacky abuse of message headers.

## DNS
The remaining challenges with email are related to the infrastructure that mail servers depend on, namely DNS.

Email addresses consist of a local username followed by "@" and a domain name. The domain name belongs to DNS, and MTAs query DNS to find the MX records of a recipient's domain name in order to know where to send an envelope to.

DNS requires that domain names are unique, and queries are performed over the Internet. But if the Earth and Mars have separate Internets, how can mail servers on either world query the same DNS and receive the same resources? 

Trying to keep Earth's DNS in sync with Mars' DNS is impractical. DNS traffic between worlds would consume too much bandwidth, and long distances mean that DNS records could become stale in transit. Syncing becomes even more difficult when other remote worlds are included.

[I-D.johnson-dtn-interplanetary-dns](https://datatracker.ietf.org/doc/draft-johnson-dtn-interplanetary-dns/02/) presents an alternative DNS structure based on the idea of separate worlds of IP based internetworks connected via BP networks. This design involves discrete root server networks; DNS is local to an world.

***

_How would applications that rely on DNS communicate with off-world assets?_

Suppose that the Moon and Mars have their own IP internetworks. Both celestial objects also have their own root DNS servers. 

On Earth, when a request for a resource located on another world is made, the IP request arrives at a gateway. The gateway translates that request into a BP request headed to the destination world's gateway. The destination gateway performs the same IP request and will return the response to the Earth gateway, and then the Earth gateway delivers the response to original requester.

So on Earth, the DNS records for those off-world resources need to point to a gateway. The true DNS information resides in its originating world and does not need to be synced with other worlds' DNS in order for resources to be accessible on any world.

***

_How would we prevent a split-horizon DNS situation where a fully qualified domain name refers to a different resource depending on which DNS a client is using?_

The solution here is to create names in DNS that are dedicated to off-world resources. One way to go about this is to create a new TLD for each remote world. Under one world's DNS, all names under these "stub domains" refer to off-world resources. A wildcard DNS record for the stub domains should point to a gateway that can reach that remote world. A policy can be instated so that these stub domains are only used to point to gateways or to sync records with the remote world to prevent the split-horizon situation.

The synced records in this stub domain need to be treated with caution. DNSSEC operation doesn't change in this scheme, so the trust anchor on Mars is different from the trust anchor on Earth. A resource record set (RRset) of a stub domain may be secured by DNSSEC, but this is secure in the context of the current world. Since DNS traffic remains local to a world, it's not possible to know if the RRset of the stub domain actually matches the true RRset from the remote world. Clients in the local world need to blindly trust the gateways are not returning incorrect off-world data.

#### Additional interactions between email and DNS

Over the years, email has been enhanced by relying on new records added to DNS; namely Sender Policy Framework (SPF); DomainKeys Identified Mail (DKIM); and Domain-based Message Authentication, Reporting, and Conformance (DMARC) for domain authentication. The usage of discrete root servers raises the question of whether any of these records are still viable.

##### SPF
SPF records list the IP addresses of the authorized outgoing mail servers of a domain. If an envelope's [RFC5321](https://www.rfc-editor.org/info/rfc5321).MailFrom address domain's SPF records don't include the IP address of the client in the SMTP transaction, then SPF is violated.

Notice that SPF information is not used in between gateways. When the bundled mail arrives at a gateway, the data will be used to create a new SMTP transaction. When an incoming mail server receives the mail, it will check the SPF records of its world which correctly associate the domain with the gateway. Indeed, synchronizing SPF records would break SPF since the gateway's IP address is not the IP address of the outgoing mail server that transferred the envelope on the other side of the gateway.

##### TLS-related records
SMTP was originally implemented without TLS. Clients couldn't unconditionally use TLS because not all existing SMTP servers implemented TLS. So to maintain backwards compatibility, opportunistic TLS was adopted in the forms of Implicit TLS and Explicit TLS. But opportunistic TLS is vulnerable to man-in-the-middle attacks: the attacker can make the client think that the server does not support the STARTTLS command or, if the client falls back to plaintext when TLS is unavailable, the attacker can drop the client's TLS connection.

To maintain backwards compatibility and mitigate this man-in-the-middle attack, DNS-Based Authentication of Named Entities (DANE) and Mail Transfer Agent Strict Transport Security (MTA-STS) can be used. A proper description of these mechanisms is beyond the scope of this article. Suffice it to say, with regards to DNS, DANE makes use of TLSA records, and MTA-STS uses a TXT record. Both DANE and MTA-STS can also make use of a TLSRPT TXT record to specify where mail servers should report security failures to.

Since TLS only occurs between servers in an IP internetwork — it is not used between gateways which use BPSec for secure communications — these TLS-related DNS records do not need to be transferred between gateways.

##### DKIM and ARC
DKIM records contain public domain keys. The private domain key is used to create a digital signature of the message. Incoming mail servers use DNS to obtain the public domain keys to verify the signature to confirm the integrity of the message.

If a client on Mars wants to verify a DKIM signature that was made by a mail server in the Earth DNS, then the mail server's DKIM TXT record needs to be published in the Mars DNS. End-to-end integrity could be achieved by sending all of the DKIM keys that the mail needs along with the envelope, and then the DKIM keys could be published in the Mars DNS to be accessed by incoming mail servers on Mars.

Moreover, since the Mars gateway is submitting a new message, it could add a DKIM signature with its own key and publish the public key as a TXT record for the domain of the [RFC5322](https://www.rfc-editor.org/info/rfc5322).From address.

But if the gateway can add a DKIM signature and publish a key for any stub domain, why does it need the original DKIM keys from the originating DNS? Even if the original message was signed, as long as the receiving gateway adds its own DKIM signature, then even if the "real" DKIM signatures fail to verify, the signature from the Mars gateway would be verified and aligned, so per Section 3.1.1 of [[RFC7489](https://www.rfc-editor.org/info/rfc7489)], DMARC still passes since it only needs one signature to align and verify.

Since both the originating DKIM key and the receiving gateway's key are published at a domain, it's not possible for an incoming server to tell which key was the original one. If that's the case, then for regular DKIM use, the original DKIM keys do not need to be published at the receiving gateway.

However, if the Authenticated Received Chain (ARC) [[RFC8617](https://www.rfc-editor.org/info/rfc8617)] is used and we'd like to keep the chain intact, then all the keys used in the chain need to be published at the receiving gateway. ARC validation at the final receiving mail server requires verifying all of the ARC-Seals in a chain, so the server will need access to each of the keys used for each of the seals.

But since bpmail is in the business of gatewaying SMTP, either the sending gateway or receiving gateway can remove ARC Seals and DKIM signatures from the messages (as per [Section 3.7.1 of RFC 5321](https://datatracker.ietf.org/doc/html/rfc5321#section-3.7.1), and the receiving gateway could add its own DKIM signature and ARC Seal.

Even if we want the original DKIM signatures to be valid in the remote world and the ARC to be intact, an [outstanding issue](#outstanding-issues) with shepherding domain keys is that they will not be protected by DNSSEC. It's impossible for the receiving gateways to verify the DNS records it received if it cannot access the root DNS.

##### DMARC
DMARC records are used by incoming mail servers to decide what to do when SPF and/or DKIM fail (e.g., whether the mail server should move the message into a spam folder or drop the message, and whether aggregate reports or failure reports should be sent to the domain owner). DMARC can also perform strict or relaxed alignment to check whether the envelope's [RFC5321](https://www.rfc-editor.org/info/rfc5321).MailFrom address domain or the DKIM signature's domain matches with the message's [RFC5322](https://www.rfc-editor.org/info/rfc5322).From address.

The main benefit of DMARC is that senders can get feedback about their authentication deployment and receivers get to check alignment. But both of these benefits are using the SPF and DKIM records in the remote world DNS. If there's a problem with authentication in the local world, it would have been noticed at the sending gateway. The DMARC alignment test and aggregate / forensic reports will be specific to the authentication deployment of the remote world. If the SPF and DKIM records aren't controlled by the domain owner (suppose they rely on the remote world's gateway to set that up correctly), then what's the point of sending reports to the domain owner?

A [comment in issue #14](https://github.com/250MHz/bpmail/issues/14#issuecomment-2753190396) also describes the complexity of trying to bring along DMARC policies. Altogether, there seems to be little benefit and high cost for sharing DMARC records across discrete DNSes.

Regardless of whether DMARC records are shared, since DMARC is still expected to work locally on a world, the Public Suffix List (PSL) needs to be synced and cached in remote worlds since incoming mail serves needs to use the PSL to figure out the organizational domain of a domain name when performing DMARC checks.

##### Encryption
The two main standards for end-to-end encryption, Secure/Multipurpose Internet Mail Extensions (S/MIME) and Open Pretty Good Privacy (OpenPGP), may both rely on public keys in DNS records: SMIMEA records and OPENPGPKEY records, respectively.

Encryption requires the public key of the recipient to be available to the sender. If signing is involved, then the public key of the sender needs to be available to the recipient. If DNS is used to store the public key, then this implies that SMIMEA and OPENPGPKEY records need to be kept in sync across worlds.

Since syncing does not seem scalable, this also rules out certificate authorities.

Much more work needs to be done on designing scalable public key infrastructure (PKI) for the SSI. Early usage of encryption seems like it will need to rely on OpenPGP and its web of trust without any PKI.

## Outstanding issues
The design of discrete IP internetworks has a major unresolved issue related to trust. There is no tenable mechanism for receiving gateways to trust that the sending DTN node is not lying.

Consider `example.com` and `example.mars`. When mail is sent from an `example.com` user on Earth to a `example.mars` mailbox on Mars, the design above would involve the message: moving from a sending mail server operated by `example.com`, to a sending gateway on Earth operated by `example.mars`, to a receiving gateway on Mars operated by `example.com`, to a receiving mail server operated by `example.mars`.

```
example.com --> example.mars --> example.com --> example.mars
Mail server       Gateway          Gateway        Mail server
```

When a message arrives at the `example.com` gateway, the gateway needs to verify that the message originated from an `example.com` sender. This could be handled with a signature by signing a hash with a private key at the sending mail server (viz., DKIM), but what's a scalable way for the public key to be accessed by the receiving gateway?