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

