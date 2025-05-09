## Contents
* [Hardware Setup](#hardware-setup)
* [Software](#software)
  * [BIND9](#bind9)
    * [BIND9 Installation](#bind9-installation)
    * [BIND9 Zone Files Setup](#bind9-zone-files-setup)
* [DNS Records](#dns-records)
* [Test Results](#test-results)


## Hardware Setup
In order for us to emulate an end-to-end connection up in space, we decided upon a setup that involves five Raspberry Pi 5's, and two network switches. Each switch symbolizes a planet's network and will connect to three Pi's each. Two Pi's will be used to replicate a client node and a gateway node. One Pi will connect to both switches and act as a DTN relay node so that users can send emails from one planet to another.

All Pi's will be connected to a USB-C power supply. The four non-relay node Pi's will have one ethernet cable connected to their respective switch. The relay node Pi will utilize two USB to ethernet adapters so that it can be connected to both switches. In order for us to access the GUI of these Pi's, we have two options. We can use a setup where we connect the Pi to a keyboard and mouse and a monitor using a micro-HDMI. We can also simply SSH into a Pi using Window's remote desktop feature.

## Software
### BIND9
BIND9 is an open-source DNS server used to resolve domain names into IP addresses. In our case, BIND9 is used in this project to simulate DNS resolution between nodes representing Earth and Mars. Each raspberry Pi communicates using custom domain names (e.g., `example.mars`, `example.com`) where BIND9 would enables hostname-to-IP mapping to mimic real world network environments. This also helps with components like Exim where it relies on domain-based addressing to route emails.

We used a custom build of BIND9 from Scott Johnson's `bmail` package to ensure compatibility with the DTN configurations. It offered better control over installation paths and zone configurations, making it easier to integrate with our custom DNS setup across both Gateway Nodes.

#### Key Configuration Elements:
  * `named.conf`: Defines the DNS zones for `example.mars`, `example.com`, etc.
  * Forward zone files: Map domain names to IPs like `192.168.1.4` 
  * Running Mode: BIND9 was run in the foreground using `-g` flag for debug visibility 

```
(Forward zone example)
example.earth    IN A 192.168.1.4
example.com      IN A 192.168.1.3
```
#### BIND9 Installation:
Download Scott Johnson's custom `bmail` folder from this link on the terminal with `wget` and unpack it with `tar`:

```
$ wget https://www.spacelypackets.com/bmail.tar.gz
$ tar -xvzf bmail.tar
```

Once extracted, go into the extracted folder by using `cd` and look for the the bind9 folder. Once it has been found you will need to extract the `bind9+ipn` folder and `cd` into it one more time. These steps will take you straight to it:
```
$ cd bmail
$ cd bmail
$ cd dns
$ cd code
$ tar -xvzf bind9+ipn.tar
$ cd bind9+ipn
$ cd bind9-9.18.28
```

When you are successfully able to get inside the correct directory, you will now have to installed the necessary dependencies:
* First and foremost, make sure you have pytest downloaded to prevent any errors:

```
$ sudo apt install python3-pytest
```
* Next, you will need to install the following dependencies down below. This ensures that BIND9 can be built with all necessary modules:

```
$ sudo apt install -y build-essential libssl-dev libcap-dev libuv1-dev libxml2-dev libjemalloc-dev libjson-c-dev pkg-config
```

  * `build-essential`: Installs basic tools and compilers like `gcc`, `make`, and other tools that are required to build software from source
  * `libssl-dev`: Enables DNSSEC and encryption support. 
  * `libcap-dev`: Supports setting Linux capabilities.
  * `libuv1-dev`: A asynchronous I/O library that is used for efficient networking and event handling.
  * `libxml2-dev`: Needed for parsing XML files.
  * `libjemalloc-dev`: A memory allocator that improves performance.
  * `libjson-c-dev`: Enables JSON support for statistics/logging modules.
  * `pkg-config`: Helps the compiler locate the above libraries during `./configure`.

Now we have to configure the bind9 build and install the files under the "/usr/local" directory. Be sure to disable DoH since we want to just use standard DNS over UDP/TCP:

```
$ ./configure --prefix=/usr/local --disable-doh
```

Once configured, the `configure` script will show a configuration summary showing the disabled features, configured paths, and compiler used and output this:
```
Configuration summary:
------------------------------------------
Optional features enabled:
    Memory allocator: jemalloc
    DNSSEC validation active by default (--enable-auto-validation)
------------------------------------------
Features disabled or unavailable on this platform:
    Small-system tuning (--with tuning)
    Allow 'dnstap' packet logging (--enable-dnstap)
    GeoIP2 access control (--enable-geoip)
    GSS-API (--with-gassapi)
    DNS Response Policy Service interface (--enable-dnsrps)
    ...
-------------------------------------------
Configured paths:
    prefix: /usr/local
    sysconfdir: ${prefix}/etc
    localstatedir: ${prefix}/var
--------------------------------------------
Compiler: gcc
    gcc (Ubuntu 13.3.0-6ubuntu2-24.04) 13.3.0
    Copyright (C) 2023 Free Software Foundation, Inc.
```
(If you want to add the disabled features to BIND9, you will need to install the features/flags and re-run `./configure` with the new flags (e.g., --enable-dnstap) you installed)


Once `./configure` completes without errors, compile the source code using:
```
$ make
```

After compilation finishes, install the binaries to the specified directory (e.g, `/usr/local/`) using the command line below which places all files, libraries, and configuration templates into the custom build path:
```
$ sudo make install
``` 

Once you have built BIND9, you should get this in return showing you were the libraries are stored:
```
--------------------------------------------
Libraries have been installed in:
    /usr/local/lib/bind
--------------------------------------------
```

We want to make sure BIND9 can properly run as a service, we need to make sure the system can locate its shared libraries. Since we installed BIND9 to a custom directory (`/usr/local`), its `.so` (shared objects) files are stored in a non-standard location (`/usr/local/lib/bind`). We can add this path to the system's library search configs to make the libraries discoverable:
```
$ echo "/usr/local/lib/bind" | sudo tee /etc/ld.so.conf.d/bind9.conf
```

After the command creates a config file, update the list of library directories:
```
$ sudo ldconfig
```

The system should be able to automatically locate shared libraries and other BIND9 components. You can now verify that BIND9 was installed correctly by checking the version:
```
$ /usr/local/sbin/named -v
```

#### BIND9 Zone Files Setup
To make DNS work in our custom network setup, we need to manually define how domain names map to IP addresses of our Raspberry Pi nodes. This is where zone files and `named.conf` configuration file come in.
  * `named.conf` is the main configuration file for BIND9. It tells the DNS server:
    * Where to find the given zone files.
    * What domains (zones) it should manage.
  * Zone files store the actual DNS records
    * For example, `example.earth. IN A 192.168.1.4` tells the DNS server that `example.earth.` points to IP `192.168.1.4`

(THIS APPLIES TO BOTH NON-GATEWAY NODES)
To begin, on both non-gateway nodes we need to create a configuration directory and `cd` into it once created, this is where BIND will look for the zone and configuration files:
```
$ sudo mkdir -p /usr/local/etc/namedb
$ cd /usr/local/etc/namedb
```

On both non-gateway nodes, create a configuration file `named.conf` inside the `../etc` directory. This is where we will manually set our server settings and insert our domains we plan to use:
```
$ sudo nano /usr/local/etc/named.conf
```

> [!IMPORTANT]
> These specific files correspond to the Earth non-gateway! Make sure to not confuse any of them to prevent errors. Each non-gateway node has its own specific zone files that correspond to it

Inside the named.conf, insert this inside the file:

```
// Main Server-wide settingsT
options {
    // Tells BIND where to find zone files (working directory)
    directory "/usr/local/etc/namedb";

    // Listen for DNS queries only on localhost, on port 1053
    // (pretty much controls which IP and port BIND listens on)
    listen-on port 53 { any; };

    // Allow any IP to make DNS queries (for local testing purposes)
    allow-query { any; };

    // Disable recursion
    recursion no;

    dnssec-validation no;
};

// Define zone to authoritative for (CHANGE THE ZONE NAMED, wasn't able to finish and create zone/file for this one)
zone "example.mars." {
    // make server the authoritative master for this zone
    type master;

    // zone file name
    file "db.example.mars";
};

// Deinfe zone to authoritative for
zone "example.com." {
    // make serverthe authoritative master for this zone
    type master;

   // zone file name
   file "db.example.com";
};
```
## DNS Records

## Test Results
We ran 3 different latency tests on the connections between the Earth node (EN) and the Earth Gateway node (EGw), the EGw and the Mars Gateway node (MGw), and finally the MGw and the Mars node (MN). The results are as follows:


EN <--> EGw:

EGw <--> MGw:

MGw <-->MN: