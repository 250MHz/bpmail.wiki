This page describes the testbed at CSULA used for bpmail's integration testing. The contents here are aimed at students working on the testbed, but other readers may find information that would be useful in setting up a network to test software for the Solar System Internet.

## Contents
* [Hardware Setup](#hardware-setup)
* [Software](#software)
  * [BIND9](#bind9)
    * [BIND9 Installation](#bind9-installation)
    * [BIND9 Zone Files Setup](#bind9-zone-files-setup)
  * [Aerc](#aerc)
    * [Aerc Installation](#aerc-installation)
* [DNS Records](#dns-records)
* [Test Results](#test-results)
 * [Email Client Performance](#email-client-performance)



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
_________________________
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

When you are successfully able to get inside the correct directory, you will now have to install the necessary dependencies:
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

Now we have to configure the bind9 build and install the files under the `/usr/local` directory. Be sure to disable DoH since we want to just use standard DNS over UDP/TCP:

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
> [!NOTE]
> If some of the current disabled features are needed for BIND9, you are still able to enable them by installing the features and re-running `./configure` with the flags/features you installed like `./configure --prefix=/usr/local --enable-dnstap`. Once configured you'll need to rebuild BIND9 once again.

Once `./configure` completes without errors, compile the source code using:
```
$ make
```

After the compilation finishes, install the binaries to the specified directory (e.g, `/usr/local/`) using the command line below which places all files, libraries, and configuration templates into the custom build path:
```
$ sudo make install
``` 

Once you have built BIND9, you should get this in return showing you where the libraries are currently stored:
```
--------------------------------------------
Libraries have been installed in:
    /usr/local/lib/bind
--------------------------------------------
```

We want to make sure BIND9 can properly run as a service and we need to make sure the system can locate the shared libraries. Since we installed BIND9 to a custom directory (`/usr/local`), its `.so` (shared objects) files are stored in a non-standard location (`/usr/local/lib/bind`). To fix this, we can add this path to the system's library search configurations to make the libraries discoverable:
```
$ echo "/usr/local/lib/bind" | sudo tee /etc/ld.so.conf.d/bind9.conf
```

After the command creates a config file, update the list of library directories:
```
$ sudo ldconfig
```

The system should be able to automatically locate the shared libraries and other BIND9 components. You can now verify that BIND9 was installed correctly by checking the version:
```
$ /usr/local/sbin/named -v
```

#### BIND9 Zone Files Setup
____________________________
To make DNS work in our custom network setup, we need to manually define how domain names map to the IP addresses of our Raspberry Pi nodes. This is where the zone files and the `named.conf` configuration file come into place.
  * `named.conf` is the main configuration file for BIND9. It tells the DNS server:
    * Where to find the given zone files.
    * What domains (zones) it should manage.
  * Zone files store the actual DNS records
    * For example, `example.earth. IN A 192.168.1.4` tells the DNS server that `example.earth.` points to IP `192.168.1.4`

> [!IMPORTANT]
> Creating a configuration directory and configuration file based on the steps below applies for BOTH non-gateway nodes. Be sure to keep the same names as well.

To begin, on both non-gateway nodes we need to create a configuration directory and `cd` into it once created, this is where BIND will look for the zone and configuration files:
```
$ sudo mkdir -p /usr/local/etc/namedb
$ cd /usr/local/etc/namedb
```

Now you need to create a configuration file `named.conf` inside the `../etc` directory. This is where you will manually set the server settings and insert the domains you plan to use:
```
$ sudo nano /usr/local/etc/named.conf
```

> [!IMPORTANT]
> These specific files correspond to the Earth non-gateway! Make sure to not confuse any of them to prevent errors. Each non-gateway node has its own specific zone files that correspond to it

For the Earth non-gateway, once the `named.conf` is created with `nano`, insert this inside the file:
```
// Main Server-wide settings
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

// Define zone to authoritative for
zone "example.com." {
    // make server the authoritative master for this zone
    type master;

   // zone file name
   file "db.example.com";
};
```

Based on the `named.conf` file, there are two zone files being used in the Earth non-gateway node which are `example.mars` and `example.com`. We will need to create the zone files which can be seen down below:

First, create the zone file for `example.com.` using `nano` in the correct directory:
```
$ sudo nano /usr/local/etc/namedb/db.example.com
```

* Once inside `db.example.com`, insert this inside the zone file:

```
$ORIGIN example.com.  ; designates the start of this zone file in the namespace
$TTL 1h               ; default expiration time of all resource records without their own TTL value
@                 IN  SOA     ns.example.com. admin.example.com. (
                                  1111111111     ; Serial
                                  1d             ; Refresh
                                  2h             ; Retry
                                  4w             ; Expire
                                  1h)            ; Minimum TTL
@                 IN  A       192.168.1.3       ; Local IPv4 address for example.com
mail              IN  A       192.168.1.3       ; Local IPv4 address for example.com
@                 IN  NS      ns.example.com.    ; Name server for example.com.
@                 IN  MX      10 mail.example.com.    ; Mail server for example.com
ns                IN  A   192.168.1.3
```

Once created, you will now need to create the zone file for `example.mars.` using `nano` once again in the same directory:

```
$ sudo nano /usr/local/etc/namedb/db.example.mars
```

* Once inside `db.example.mars`, insert this inside the file:
```
$ORIGIN example.mars.  ; designates the start of this zone file in the namespace
$TTL 1h               ; default expiration time of all resource records without their own TTL value
@                 IN  SOA     ns.example.mars. admin.example.mars. (
                                  1111111111     ; Serial
                                  1d             ; Refresh
                                  2h             ; Retry
                                  4w             ; Expire
                                  1h)            ; Minimum TTL
@                 IN  A       192.168.1.4       ; Local IPv4 address for example.mars
@                 IN  NS      ns.example.mars.    ; Name server for example.mars.
mail              IN  A       192.168.1.4
@                 IN  MX      10 mail.example.mars.    ; Mail server for example.mars
@                 IN IPN      5
ns                IN  A       192.168.1.3 ; Alias for name server (points to example.mars.)
```

> [!IMPORTANT]
> The files down below are now needed for the Mars non-gateway node now. The zone files and a `named.conf` file will still be needed as well but with different configurations. Make sure to not confuse these files.

For the Mars non-gateway node, once the `named.conf` is created with `nano`, insert this inside the file:
```
// Main server-wide settings
options {
    // Tells BIND where to find zone files (working directory)
    directory "/usr/local/etc/namedb";

    // Listen for DNS queries only o n local host, post 1053
    // (to keep it simple: controls which IP and port BIND listens on)
    listen-on port 53 { any; };

    // Allow any IP to make DNS queires (for local testing purposes)
    allow-query { any; };

    // Disable recursion
    recursion no;

    dnssec-validation no;
};

//Define zones to authoritative for
zone "example.mars." {
     // Makes it so this server is the authoritative master for this zone
     type master;

     // zone file name
     file "db.example.mars";
};

//Define zones to authoritative for
zone "example.com." {
     // Makes it so this server is the authoritative master for this zone
     type master;

     // zone file name
     file "db.example.com";
};
```

Similar to the Earth non-gateway, the `named.conf` us using two zone files which will now be needed for `example.mars.` and `example.com`. 

To start off you can create the zone file for `example.com.` using `nano` in the correct directory:
```
$ sudo nano /usr/local/namedb/db.example.com
```

* Once inside the `db.example.com`, insert this inside the file:

```
$ORIGIN example.com.  ; designates the start of this zone file in the namespace
$TTL 1h               ; default expiration time of all resource records without their own TTL value
@                 IN  SOA     ns.example.com. admin.example.com. (
                                  1111111111     ; Serial
                                  1d             ; Refresh
                                  2h             ; Retry
                                  4w             ; Expire
                                  1h)            ; Minimum TTL
@                 IN  A       192.168.1.5       ; Local IPv4 address for example.com
@                 IN  NS      ns.example.com.    ; Name server for example.com.
mail              IN  A       192.168.1.5       ; Local IPv4 address for example.com
@                 IN  MX      10 mail.example.com.    ; Mail server for example.com
@                 IN  IPN     4
ns                IN  A   192.168.1.6
```

You will now need to create the zone file for `example.mars.` using `nano` once again in the same directory:
```
$ sudo nano /usr/local/etc/namedb/db.example.mars
```

* Once inside `db.example.mars` using `nano`, insert this inside the file:
```
$ORIGIN example.mars.  ; designates the start of this zone file in the namespace
$TTL 1h               ; default expiration time of all resource records without their own TTL value
@                 IN  SOA     ns.example.mars. admin.example.mars. (
                                  1111111111     ; Serial
                                  1d             ; Refresh
                                  2h             ; Retry
                                  4w             ; Expire
                                  1h)            ; Minimum TTL
@                 IN  A       192.168.1.6       ; Local IPv4 address for example.mars
mail                 IN  A       192.168.1.6       ; Local IPv4 address for example.mars
@                 IN  NS      ns.example.mars.    ; Name server for example.mars.
@                 IN  MX      10 mail.example.mars.    ; Mail server for example.mars
ns                IN  A   192.168.1.6                  ; Alias for name server (points to example.mars.)
```

Now that both non-gateway nodes are setup with the `named.conf` file and zone files. You can now start BIND9 manually to start testing the zone files.:
```
sudo /usr/local/sbin/named -c /usr/local/etc/named.conf -g
```
* `-c`: specifies your config file
* `-g`: keeps BIND in the foreground to see log directly

When starting BIND9 manually, make sure your output contains these in it or something similar indicating that it ran correctly:
```
zone earth.local/IN: loaded serial 1
all zones loaded
running
```

Now that BIND9 was started correctly, open a second terminal and use `dig` to query into the zone files:
```
[INSERT DIG COMMAND FOR ZONE FILES]
```

If the `dig` command runs without errors, you should get something similar to this indicating BIND works correctly. `Status` will indicate whether there are any errors in the zone file:
```
[INSERT DIG COMMAND OUTPUT]
```

### Aerc
Aerc is a lightweight, terminal-based email client that we ended up using as an alternative to Thunderbird for sending and receiving emails via Exim over Delay Tolerant Network (DTN). Unlike Thunderbird which is a GUI-based client, Aerc runs entirely in the command line and consumes very few system resources, mkaing it ideal for our Raspberry Pi testbed.

Key Features:
  * Integrates with `vim`/`nano` as the email editor
  * Support for MIME and attachments
  * Supports multiple email accounts and tabbed inboxes
  * Connects to local or remote SMTP/IMAP servers (such as Exim)

#### Aerc Installation
>[!IMPORTANT]
> Aerc should only be installed on the non-gateway nodes! It is only used as a mail client to be able to view incoming emails or send emails from the non-gateway node to the gateway node.

The installation for Aerc is very straight forward but for the configuration, it all depends on how it is going to be used.

First and foremost, install Aerc with this command:
```
$ sudo apt install aerc
```
You may want to verify the installation and can be done by entering this command and you get an output similar to this in return:
```
$ aerc -v
aerc 0.17.0 +notmuch-5.6.0 (go1.22.2 amd64 linux 2024-10-24)
```
That should be all to it! To be able to run aerc you would have to type this:
```
$ aerc
```
Like previously mentioned, some of the configuration settings may depend on how the project is being set up. Some of the configuration that will be asked are shown like shown below. Once setup correctly, the actual mail client will boot up showing the mailbox and other features included:
```
Configure email source

Protocol
    [IMAP]    [JMAP]    [Maildir]    [Maildir++]    [notmuch]

Username
>
Password
]
Server address (or path to email store)
>
Transport security
    [SSL/TLS]    [SSL/TLS+OAUTHBEARER]    [SSL/TLS+XOAUTH2]    [STARTTLS]    [Insecure]
```
## DNS Records

## Test Results
We ran 3 different latency tests on the connections between the Earth node (EN) and the Earth Gateway node (EGw), the EGw and the Mars Gateway node (MGw), and finally the MGw and the Mars node (MN). The results are as follows:


EN <--> EGw:
![en_eq_latency_plot](https://github.com/user-attachments/assets/2517b357-9aaa-4657-aa5c-956e8ae6a98e)

EGw <--> MGw:
![Eg_Mg_latency_plot](https://github.com/user-attachments/assets/d01da18f-62cf-4fad-949e-a564e502788e)

MGw <-->MN:
![mg_mn_latency_plot](https://github.com/user-attachments/assets/38db4529-d9d8-4cea-986d-3021663e160c)

### Email Client Performance
During testing, Thunderbird frequently caused the Raspberry Pi devices to crash or become unresponsive due to high resource usage. This made it difficult to consistently have a reliable environment. As a result, we decided to switch to AERC, since it was more stable and lightweight for our email operations.

>[!NOTE]
> This does not mean Thunderbird cannot be used. Thunderbird would still be able to be used with minor configurations to it but be aware that it may cause the Raspberry Pi to crash or dramatically slow it down.