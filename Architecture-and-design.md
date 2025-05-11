> [!NOTE]
> As of May 9, 2025, bpmail is very rudimentary so the content of this page should not be interpreted as a final design. Rather, this page exists to document the existing design.
<!-- Remove this note when the new design is created -->

This page provides an overview of bpmail's architecture and internal design decisions.

## Contents
* [Architecture overview](#architecture-overview)
  * [Data format](#data-format)
  * [Operation](#operation)
* [Internal design](#internal-design)
  * [bpmailsend](#bpmailsend)
  * [bpmailrecv](#bpmailrecv)
* [Regression tests](#regression-tests)

## Architecture overview
bpmail enables a gateway SMTP system (as defined in [Section 2.3.10 of RFC 5321](https://datatracker.ietf.org/doc/html/rfc5321#section-2.3.10)) to enable a SMTP transaction to work across a non SMTP environment. Unlike usual gateways, there is no interest in enabling mail to be addressed and delivered within the non SMTP environment.

The generalized case to handle is two SMTP environments on separate internetworks that are only connected with BP. SMTP works in both environments up to gateways which are running bpmail. bpmail's responsibility is to enable SMTP transactions destined for the other world to work across the BP environment.

### Data format
The SMTP transaction needs to work without round-trip communication between the gateways. All information needed to start and complete the SMTP transaction at the receiving end needs to be transmitted at once. [RFC 2442](https://datatracker.ietf.org/doc/html/rfc2442) defines the application/batch-smtp media type. The specification doesn't give examples of an application/batch-SMTP object. The only software that the bpmail authors are aware of that can generate and process batch SMTP is Exim, and Exim's source code and documentation does not seem to have ever mentioned RFC 2442. RFC 2442 is also labeled as "legacy" and is not endorsed by the IETF. 

Given the lack of resources on the application/batch-SMTP media type, RFC 2442 should only be read by bpmail developers to understand how a SMTP transaction can be frozen, but a batch SMTP implementation need not strictly follow RFC 2442 and should likely be based on Exim's implementation which is what most users think about when they hear "batch SMTP".

### Operation
Given the ability to freeze and thaw a SMTP transaction, the operation is straightforward. When a SMTP transaction arrives at its destination at a gateway mail system, rather than outputting a message to a MDA, a batch SMTP object should be generated and given to bpmailsend(1) as standard input. 

bpmailsend(1) compresses the batch SMTP object and sends it to the receiving gateway that is running bpmailrecv(1). bpmailrecv(1) decompresses the batch SMTP object, removes the Return-Path header per [Section 4.4 of RFC 5321](https://datatracker.ietf.org/doc/html/rfc5321#section-4.4), optionally checks the domains of addresses in the RFC5322.From header for IPN (RRTYPE 264) records to see if the sending ION node is permitted to gateway for the domain, and then outputs the batch SMTP process to standard output.

The user is responsible for processing the batch SMTP object and submitting into the world's local SMTP environment. 

![Data flow diagram showing how bpmailsend and bpmailrecv handle data with other components](https://github.com/user-attachments/assets/0c5670dd-0994-4b93-9857-19a2558628e3)

## Internal design
### bpmailsend
bpmailsend(1) is implemented in a single C file: `bpmailsend.c`. The code is simple: read from standard input until encountering the null character, compress the data with zlib, and then send the message using `dtpc_send()`.

To send with ION, data needs to be written to the SDR, so there are three writes occurring. From standard input into a buffer allocated with getdelim(3), compressing the data and then storing it into a smaller buffer, and then allocating space in the SDR and copying the compressed data into the SDR. This is an unnecessary amount of copying. Ideally, data  should be read from standard input, compressed, and then stored in the SDR in just one write without creating multiple buffers. The difficulty here is knowing how large the data is from standard input without having to read up to the null character since inserting into the SDR and the API for sending with BP requires the size of the data as an argument.

The program takes ownership of a DTPC topic ID with `dtpc_open()`. Since only one process can own a topic at a time, splitting sending and receiving into separate programs means that a node cannot run bpmailsend(1) and bpmailrecv(1) with the same topic ID. This is a major limitation which can be addressed by sharing ownership of the topic ID between the two running processes (bpmailrecv(1) can call `dtpc_close()` when sending needs to happen) or by removing DTPC altogether (see [issue #28](https://github.com/250MHz/bpmail/issues/28)).

zstd or Brotli should probably be used as the compression library; they offer better density than zlib with comparable speeds. zlib is used in the implementation only due to convenience.

### bpmailrecv
bpmailrecv(1) is implemented in a single C file: `bpmailrecv.c`. Receiving is more complicated than sending.

The c-ares library is initialized if the `--no-verify-ipn` option is not used. bpmailrecv(1) acquires ownership of a DTPC topic ID and then blocks until it receives data at the topic. When data is received, it uses malloc(3) to create a buffer to read and store from the SDR. Another `malloc()` call occurs when dynamically decompressing the data with zlib. The GMime library is initialized and attempts to read the decompressed buffer.

> [!NOTE]
> As of May 9, 2025, the decompressed data is just read directly without checking to see if the message is a batch SMTP object. Since batch SMTP objects are not MIME messages (only the DATA of the envelope is expected to be a MIME message), using GMime to parse the decompressed data should always fail.

If GMime cannot parse the data, then the operation fails by default and bpmailrecv(1) returns an error code. However, if the `--allow-invalid-mime` option is used, then bpmailrecv(1) exits successfully and outputs the decompressed data to standard output.

If `--no-verify-ipn` is not used, bpmailrecv(1) will attempt to verify that the source node number is listed in the IPN records of the domains of the addresses in the RFC5322.From header.

* ION only provides the source EID as a string, so various functions from `<string.h>` are used to extract the node number from the old IPN URI format (`ipn:node_number:service_number`) which is converted to an `unsigned long long` with strtoull(3).
* `InternetAddressMailbox` structs are obtained with `internet_address_list_get_address()`. From each struct, the address is encoded with Internationalizing Domain Names in Applications with `internet_address_mailbox_get_idn_addr()`, and the domain is assumed to be the substring after the `@` character.
* ares_query_dnsrec(3) is used to make queries to each domain for IPN records (see [I-D.johnson-dns-ipn-cla](https://datatracker.ietf.org/doc/draft-johnson-dns-ipn-cla/07/)). IPN records store an unsigned 64-bit integer in big-endian. Since IPN types are obscure, the record value has to be access as raw bytes with ares_dns_rr_get_bin(3). The value is converted to the system's local endianness and compared with the source node's node number.
* If any domain does not list the source node's node number in an IPN record, then verification fails and bpmailrecv(1) does not output any data.

Afterwards, Return-Path headers are stripped from the message. A `GMimeStream` to standard output is created with `g_mime_stream_pipe_new(fileno(stdout))`, and the modified message is written to this stream while formatting line endings with CRLF with the `GMIME_NEWLINE_FORMAT_DOS` option.

bpmailrecv(1) needs to obtain ownership of a DTPC topic ID while blocking. Criticism of this design from the [bpmailsend](#bpmailsend) section applies here as well.

## Regression tests
This section describes the design of the regression tests in the `test/` directory in the source tree. These tests are ran on a loopback machine and should not be confused for the integration tests that are ran on a testbed.

Tests are written in Python and use the [pytest](https://docs.pytest.org/en/stable/) framework. A pytest test function should be written for every possible execution path.

Tests are divided between tests that need ION to be running (under the `TestWithIon` class) and those that do not need ION. The `TestWithIon` tests use a pytest fixture which starts ION before running any test and stops ION with `killm` after all the `TestsWithIon` tests are finished. ION has significant overhead to start and tear down, so tests should be written to start and stop ION only once in a test session.

A fixed DNS resolver written with [dnslib](https://github.com/paulc/dnslib) which only has IPN (RRTYPE 264) records is also started alongside ION in `TestWithIon`.