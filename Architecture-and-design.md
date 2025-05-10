> [!NOTE]
> As of May 9, 2025, bpmail is very rudimentary so the content of this page should not be interpreted as a final design. Rather, this page exists to document the existing design.
<!-- Remove this note when the new design is created -->

This page provides an overview of bpmail's architecture and internal design decisions.

## Architecture overview
bpmail enables a gateway SMTP system (as defined in [Section 2.3.10 of RFC 5321](https://datatracker.ietf.org/doc/html/rfc5321#section-2.3.10)) to enable a SMTP transaction to work across a non SMTP environment. Unlike usual gateways, there is no interest in enabling mail to be addressed and delivered within the non SMTP environment. 

### Data format
The SMTP transaction needs to work without round-trip communication between the gateways. All information needed to start and complete the SMTP transaction at the receiving end needs to be transmitted at once. [RFC 2442](https://datatracker.ietf.org/doc/html/rfc2442) defines the application/batch-smtp media type. The specification doesn't give examples of an application/batch-SMTP object. The only software that the bpmail authors are aware of that can generate and process batch SMTP is Exim, and Exim's source code and documentation does not seem to have ever mentioned RFC 2442. RFC 2442 is also labeled as "legacy" as is not endorsed by the IETF. 

Given the lack of resources on application/batch-SMTP, RFC 2442 should only be read by bpmail developers to understand how a SMTP transaction can be frozen, but a batch SMTP implementation need not strictly follow RFC 2442 and should likely be based on Exim's implementation which is what most users think about when they hear "batch SMTP".

### Operation
Given the ability to freeze and thaw a SMTP transaction, the operation is straightforward. When a SMTP transaction arrives at its destination at a gateway mail system, rather than outputting a message to a MDA, a batch SMTP object should be generated and given to bpmailsend(1) as standard input. 

bpmailsend(1) compresses the batch SMTP object and sends it to the receiving gateway that is running bpmailrecv(1). bpmailrecv(1) decompresses the batch SMTP object, removes the Return-Path header per [Section 4.4 of RFC 5321](https://datatracker.ietf.org/doc/html/rfc5321#section-4.4), optionally checks the domains of addresses in the RFC5322.From header for IPN (RRTYPE 264) records to see if the sending ION node is permitted to gateway for the domain, and then outputs the batch SMTP process to standard output.

The user is responsible for processing the batch SMTP object and submitting into the world's local SMTP environment. 



## Main architecture

This page explains the high-level architecture behind the bpmailsend.c and bpmailrecv. utilities. These tools handle MIME message delivery using DTPC (Delay-Tolerant Payload Conditioning) with compression and SDR(Shared Data Region) storage.

## Bpmailsend.c - Sending Email Payloads
# Purpose

bpmailsend.c reads MIME-fomatted data from standard input, compresses it using it zlib, and transmit it using the DTPC protocol to a configured destination EID(Endpoint ID).

# Argument Parsing

```
while ((ch = getopt(argc, argv, "t:")) != -1) {
    // Parse optional topic ID
}
```

* Supports -t <topic_id> to select the DTPC topic (default is 25).
* Expects two final positional arguments: profile_id and dest_eid.

```
if (argc != 2) usage();

profile_id = strtoul(argv[0], ...);
dest_eid = argv[1];
```

# DTPC Setup
```
dtpc_attach();
dtpc_open(topic_id, NULL, &sap);
sdr = bp_get_sdr();
```

* Attaches to the DTPC system
* Open the selected topic
* Gets a handle to the SDR(Shared data region)

```
ssize_t content_size = getdelim(&content, &content_cap, '\0', stdin);
```

* Reads the entire MIME message from stdin into memory
* Uses getdelim() to read until EOF

# Compress the Input

```
uLong compressed_size = compressBound(content_size);
Bytef *compressed = malloc(compressed_size);
```

```
compress(compressed, &compressed_size, (Bytef *)content, content_size);
```

* Uses zlib's compress() to reduce message size
* compressBound() ensures enough space is allocated

# Store in SDR

```
sdr_begin_xn(sdr);
SdrObject adu_payload = sdr_insert(sdr, compressed, compressed_size);
sdr_end_xn(sdr);
```

* SDR transactions are used to safely insert data
* sdr_insert() stores the payload and returns a handle to it
* SDR = a transactional memory system used by DTN

# Send the Payload

```
dtpc_send(profile_id, sap, dest_eid, ..., adu_payload, compressed_size);
```

* Sends the payload using DTPC's API
* Includes profile ID, destination EID, and the SDR object handle

# Bpmailrecv.c - Receiving Emails

# Receive DTPC Payload

```
dtpc_receive(sap, &dlv, BP_BLOCKING);
```

* Waits for a payload to arrive.

```
sdr_read(sdr, received_data, dlv.item, dlv.length);
```

* Reads compressed payload from SDR using the handle

# Decompress Payload

```
Bytef *decompressed = inflate_dynamic((const Bytef *)received_data, dlv.length, &decompressed_size);
```

* Uses a dynamic buffer with zlib's inflate() to decompress the message
* Handles growing the buffer if output expands during decompression

# MIME Parsing with GMime

```
GMimeStream *istream = g_mime_stream_mem_new_with_buffer(...);
GMimeParser *parser = g_mime_parser_new_with_stream(istream);
GMimeMessage *message = g_mime_parser_construct_message(parser, NULL);
```

* Constructs a MIME message from the decompressed buffer
* Uses the GMime library

