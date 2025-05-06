bpmail is expected to run on a subset of the Unix-like systems supported by ION. While bpmail's dependencies may work on more systems, building is only tested on Linux and FreeBSD.

This page explains bpmail's requirements and how to build bpmail from source.

## General requirements
* bpmail uses [Meson](https://mesonbuild.com/) as its build system.
* C17-compliant C compiler. Either GCC or Clang are recommended.
* C library with functionality from the 2008 edition of the POSIX standard (IEEE Standard 1003.1-2008).
* The zlib compression library.

Apart from Meson, the above requirements are usually pre-installed on most Linux distributions and FreeBSD.

## ION
bpmail relies on [ION](https://github.com/nasa-jpl/ION-DTN) for all DTN related operations. [ION's documentation](https://ion-dtn.readthedocs.io/en) includes a quick start guide which explains how to build and use ION. Users unfamiliar with ION are encouraged to read the quick start guide since bpmail relies on ION being properly configured.

> [!IMPORTANT]
> Build ION with Mbed TLS 2.28.10 unless there is good reason not to. Without BPSec, ION cannot guarantee the authenticity of bundles.

> [!NOTE]
> ION does not use semantic versioning. 4.1.3s is significantly different than 4.1.3. It's recommended to install the [latest release](https://github.com/nasa-jpl/ION-DTN/tags) available.

bpmail uses Delay-Tolerant Payload Conditioning (DTPC), so the ION node that is using bpmail must have DTPC initialized and the DTPC clock and daemon running. In order for bpmail to send data out, a DTPC transmission profile must also be added. (DTPC transmission profiles only apply at the sending side. If bpmail is only used for receiving, then a DTPC profile is unnecessary.)

In any production environment, BPSec policies should be added to authenticate incoming and outgoing bundles. See [Security_Policy_User_Manual.docx](https://github.com/nasa-jpl/ION-DTN/blob/current/Security_Policy_User_Manual.docx) in the root of the ION source tree for more information.



