bpmail is expected to run on a subset of the Unix-like systems supported by ION. While bpmail's dependencies may work on more systems, building is only tested on Linux and FreeBSD.

This page explains bpmail's requirements and how to build bpmail from source.

> [!CAUTION]
> bpmail is currently a proof of concept and should not be used in a production environment.

## Contents
* [General requirements](#general-requirements)
* [ION](#ion)
* [GMime](#gmime)
* [c-ares](#c-ares)
* [Test environment](#test-environment)
* [Building from source](#building-from-source)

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

In any production environment, BPSec policies should be used to authenticate incoming and outgoing bundles. See [`Security_Policy_User_Manual.docx`](https://github.com/nasa-jpl/ION-DTN/blob/current/Security_Policy_User_Manual.docx) in the root of the ION source tree for more information.

## GMime
bpmail uses the [GMime](https://github.com/jstedfast/gmime) library to parse MIME messages. GMime should be built with Libidn2 to handle internationalized domain names.

> [!NOTE]
> The GMime package available through your system's package manager may not be built with Libidn2. If bpmail is built with such a GMime, then bpmail won't be able to handle internationalized domain names.

Download the 3.2.15 release ("gmime-3.2.15.tar.xz") from GMime's [releases page](https://github.com/jstedfast/gmime/releases), and unpack it with `tar`: 
```
$ tar -xvf gmime-3.2.15.tar.xz
```
> [!NOTE]
> Versions earlier than 3.2.15 may work, but bpmail has only been tested with 3.2.15.

For more information on building GMime, see [`docs/reference/building.sgml`](https://github.com/jstedfast/gmime/blob/master/docs/reference/building.sgml) in the GMime source tree. The following is a short explanation that should be sufficient for bpmail users.

GMime uses Autotools as its build system. After installing the dependencies (Glib and Libidn2), run the `configure` script. If Libidn2 is found, the `configure` script will note that Libidn2 is supported:
```
$ MAKE=gmake ./configure
[...]
Configuration:

  Source code location:  .
  Install prefix:        /usr/local
  Compiler:              gcc

  Documentation:         no

  Profiling enabled:     no
  Coverage enabled:      no

  Large file support:    no
  Console warnings:      no
  PGP/MIME support:      yes (via GpgME)
  S/MIME support:        yes (via GpgME)
  libidn2 support:       yes

  GObject introspection: yes
  Vala bindings:         no
```

> [!TIP]
> If running `configure` shows:
> ```
> checking preferred charset formats for system iconv... no
> not found
> ```
> Try specifying a libiconv (either `gnu` or `native`):
> ```
> $ MAKE=gmake ./configure --with-libiconv=gnu
> [...]
> checking preferred charset formats for system iconv... yes
> found
> [...]
> ```
> Otherwise, continuing to build without libiconv can lead to an error:
> ```
> $ gmake
> [...]
>   CCLD     charset-map
> /usr/local/bin/ld: charset-map.o: undefined reference to symbol 'libiconv_open'
> /usr/local/bin/ld: /usr/local/lib/libiconv.so.2: error adding symbols: DSO missing from command line
> collect2: error: ld returned 1 exit status
> gmake[3]: *** [Makefile:817: charset-map] Error 1
> [...]
> ```

After running `configure`, build with `gmake` and install as a substitute user:
```
$ gmake
$ sudo gmake install
```

> [!IMPORTANT]
> Meson uses `pkg-config` to handle the `gmime-3.0` dependency. To see what paths `pkg-config` searches for `.pc` files, use `pkg-config --variable pc_path pkg-config`. `gmake install` may install the `gmime-3.0.pc` file in a directory that's not in `pc_path`. In this case, either
> * Move the `gmime-3.0.pc` file from its installed location to a path that `pkg-config` can find, or 
> * When setting up a build directory for bpmail with Meson, specify additional paths for pkg-config with `--pkg-config-path`. For example, if `gmime-3.0.pc` is in the `/usr/local/lib/pkgconfig` directory, then use `meson setup --pkg-config-path "/usr/local/lib/pkgconfig" [builddir]`.

[//]: # (might move this example for --pkg-config-path to a later section and just reference it here.)

## c-ares
bpmail uses the [c-ares](https://c-ares.org/) library to perform DNS queries. The c-ares binary package available through your system's package manager will likely work. To build from source, see [`INSTALL.md`](https://github.com/c-ares/c-ares/blob/main/INSTALL.md) in the root of the c-ares source tree.

> [!NOTE]
> bpmail has only been tested with c-ares v1.34.5. Earlier versions may work but have not been tested. (Earlier than 1.28.0 will certainly not work since bpmail uses `ares_query_dnsrec()` which was added in 1.28.0).

## Test environment
To run the regression tests, Meson must be able to find a Python installation with [pytest](https://docs.pytest.org/en/stable/) and [dnslib](https://github.com/paulc/dnslib). It's recommended to install these packages in a [virtual environment](https://docs.python.org/3/library/venv.html). 

At the root of the source tree, create and active the virtual environment, and install the packages before continuing with the instructions to build bpmail:
```
$ python3 -m venv .venv
$ source .venv/bin/activate
$ pip install pytest dnslib
```

## Building from source
At the root of the source tree, initialize the build with `meson setup` and perform the build with `meson compile`:
```
$ meson setup build
$ meson compile -C build
```

Install with `meson install` as a substitute user:
```
$ sudo meson install -C build
```

Uninstall with `ninja uninstall` as a substitute user:
```
$ sudo ninja uninstall -C build
```