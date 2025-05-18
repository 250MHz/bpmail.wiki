This page describes the testbed at CSULA used for bpmail's integration testing. The contents here are aimed at students working on the testbed, but other readers may find information that would be useful in setting up a network to test software for the Solar System Internet.

## Contents
* [Overview](#overview)
* [Topology](#topology)
* [Software](#software)
  * [Operating system](#operating-system)
  * [BIND9](#bind9)
  * [docker-mailserver](#docker-mailserver)
  * [Exim](#exim)
  * [ION](#ion)
  * [bpmail](#bpmail)
* [Test results](#test-results)
* [Miscellaneous topics](#miscellaneous-topics)
  * [Internet connection](#internet-connection)
  * [Desktop environment problems](#desktop-environment-problems)
* [Future plans](#future-plans)

## Overview
The project's goal is to enable Internet hosts unaware of DTN to transparently use traditional email protocols to send emails to mailboxes on another world.

The test network needs to simulate multiple SMTP environments. The closer these environments are to simulating the possible ways email is used in the real Internet, the more test cases can be performed on the testbed.

The testbed currently has four hosts to simulate two worlds (Earth and Mars). On each world, one host represents a regular Internet host that's unaware of DTN, and the other host is a DTN-aware gateway.

## Topology
There are four Raspberry Pi 5 devices connected to a single switch.
| Hostname | IP Address | user | Description |
| - | - | - | - |
| rpi503 | 192.168.1.3 | earth | Earth non-gateway |
| rpi504 | 192.168.1.4 | dtn | Earth Gateway (ipn:4) |
| rpi505 | 192.168.1.5 | dtn | Mars Gateway (ipn:5) |
| rpi506 | 192.168.1.6 | mars | Mars non-gateway |

> [!NOTE]
> [Section 4.4 of the IPNSIG SSI Architecture and Governance Report](https://drive.google.com/file/d/1anMcVEqXjNtk5gdo_qce28SowusXKkfi/view) concludes that "IPv6 should be the only IP version used in space" (p. 17). Ideally, the Mars hosts should only have IPv6 addresses, but as of v4.1.3s, ION does not support IPv6 addresses, so IPv4 is used for convenience.

The non-gateways host their world's root DNS server and a mail server for a local-world domain. The gateways host a mail server for an off-world domain and run ION and bpmail.

## Software
The list of software on the non-gateways and gateways are nearly identical across both worlds. The ones with configuration worth noting are described here.

**Non-gateway**
* BIND9
* docker-mailserver

**Gateway**
* Exim
* ION
* bpmail

All hosts also run chrony and sync their times with rpi505 as the NTP server.

### Operating system
All four hosts run Ubuntu 24 LTS which is an accessible OS for students not familiar with Unix-like OSes. OpenSSH is set up on all devices to let students connect their laptop to the switch and SSH into every device.

### BIND9
#### Building and installing BIND9
To support the IPN RRTYPE (264), the non-gateways use a custom build of BIND9 from Scott Johnson's [`bmail`](https://www.spacelypackets.com/bmail.tar.gz) (WARNING: download link).

The contents of the `bmail/dns/code/bind9+ipn.tar.gz` archive file has a modified version of BIND 9.18.28. BIND9 uses Autotools as its build system, see the ["Building BIND 9"](https://github.com/isc-projects/bind9/blob/main/doc/arm/build.inc.rst) section in the BIND 9 Administrator Reference Manual for more information.

BIND9 should be built with support for internationalized domain names (IDN) to enable tests that involve IDNs.

As of May 18, 2025, the `configure` command used on both non-gateways was: `./configure --prefix=/usr/local --disable-doh`. `named` and the various BIND 9 libraries are in `/usr/local`.

> [!TIP]
> The shared libraries are installed to `/usr/local/lib/bind`. `/usr/local/lib` is not in the default Ubuntu path, so the BIND9 libraries won't be discoverable. We can create a file in `/etc/ld.so.conf.d` with this path:
> ```
> $ echo "/usr/local/lib/bind" | sudo tee /etc/ld.so.conf.d/bind9.conf
> $ sudo ldconfig
> ```

#### Configuration
BIND9's configuration files on both non-gateways are in `/usr/local/etc/namedb`. Both non-gateways should have zone files for `example.com.` and `example.mars.`.

The [[interplanetary DNS design|Introduction#dns]] that bpmail uses requires these names to refer to different resources depending on the planet.

The following table describes the records hosted on the Earth non-gateway (rpi503). All records have a TTL of 1 hour.
| Name | Class | Type | Value |
| - | - | - | - |
| example.com. | IN | SOA | ns.example.com. admin.example.com. (1111111111 1d 2h 4w 1h) |
| example.com. | IN | A | 192.168.1.3 |
| mail.example.com. | IN | A | 192.168.1.3 |
| example.com. | IN | MX | 10 mail.example.com. |
| example.com. | IN | NS | ns.example.com. |
| ns.example.com. | IN | A | 192.168.1.3 |
| example.mars. | IN | SOA | ns.example.mars. admin.example.mars. (1111111111 1d 2h 4w 1h) |
| example.mars. | IN | A | 192.168.1.4 |
| mail.example.mars. | IN | A | 192.168.1.4 |
| example.mars. | IN | MX | 10 mail.example.mars. |
| example.mars. | IN | NS | ns.example.mars. |
| ns.example.mars. | IN | A | 192.168.1.3 |
| example.mars. | IN | IPN | 5 |

The following table describes the records hosted on the Mars non-gateway (rpi506). All records have a TTL of 1 hour.
| Name | Class | Type | Value |
| - | - | - | - |
| example.mars. | IN | SOA | ns.example.com. admin.example.com. (1111111111 1d 2h 4w 1h) |
| example.mars. | IN | A | 192.168.1.6 |
| mail.example.mars. | IN | A | 192.168.1.6 |
| example.mars. | IN | MX | 10 mail.example.mars. |
| example.mars. | IN | NS | ns.example.mars. |
| ns.example.mars. | IN | A | 192.168.1.6 |
| example.com. | IN | SOA | ns.example.com. admin.example.com. (1111111111 1d 2h 4w 1h) |
| example.com. | IN | A | 192.168.1.5 |
| mail.example.com. | IN | A | 192.168.1.5 |
| example.com. | IN | MX | 10 mail.example.com. |
| example.com. | IN | NS | ns.example.com. |
| ns.example.com. | IN | A | 192.168.1.5 |
| example.com. | IN | IPN | 4 |

#### Running BIND9
We currently just run BIND9 with `sudo /usr/local/sbin/named -c /usr/local/etc/named.conf`. When accessing the non-gateway from a different terminal, you can stop the server with kill(1). Use ps(1) to find the process' PID.

### docker-mailserver
The non-gateways are supposed to simulate existing SMTP environments in the Internet. [`docker-mailserver` (DMS)](https://docker-mailserver.github.io/docker-mailserver/latest/) is set up on the non-gateways which should let us easily simulate most email use cases.

On rpi503, the FQDN is `mail.example.com.`. On rpi506, the FQDN is `mail.example.mars.`. We use [self-signed TLS certificates](https://docker-mailserver.github.io/docker-mailserver/latest/config/security/ssl/#self-signed-certificates) and used DMS's documentation's suggestion for [generating self-signed certificates](https://docker-mailserver.github.io/docker-mailserver/latest/config/security/ssl/#self-signed-certificates). In addition to providing the certs to DMS, the host OS also needs to recognize the certs — the certs were copied into the non-gateway's `/usr/share/ca-certificates` to enable IMAPS (since the MUA we use is located on the non-gateways), and the certs were also added to the gateways to enable SMTP for relay to use STARTTLS.

### Exim
The [[Exim configuration|Configuration#exim]] describes the same configuration used for Exim on the gateways.

> [!NOTE]
> The testbed should use the same Exim configuration as the one described on the configuration page so that we can test that the information on the configuration page works correctly.

### ION
rpi504 uses node number 4 and rpi505 uses node number 5. The nodes should use LTP over UDP as their convergence layers. [[DTPC|Configuration#dtpc]] should also be enabled.

### bpmail
Follow the instructions from the [[Getting started|Getting-started]] page to build the software. bpmail needs to be rebuilt frequently once the test suite is developed since tests should be ran for PRs.

## Test results
We ran 3 different latency tests on the connections between the Earth node (EN) and the Earth Gateway node (EGw), the EGw and the Mars Gateway node (MGw), and finally the MGw and the Mars node (MN). The results are as follows:

EN <--> EGw:
![en_eq_latency_plot](https://github.com/user-attachments/assets/2517b357-9aaa-4657-aa5c-956e8ae6a98e)

EGw <--> MGw:
![Eg_Mg_latency_plot](https://github.com/user-attachments/assets/d01da18f-62cf-4fad-949e-a564e502788e)

MGw <-->MN:
![mg_mn_latency_plot](https://github.com/user-attachments/assets/38db4529-d9d8-4cea-986d-3021663e160c)

## Miscellaneous topics
### Internet connection
The school does not let us connect the testbed to the secure service set. Do not connect to the CSULA-SECURE SSID with your school account. Do not connect to the CSULA-GUEST SSID (trying to install packages via `apt` on the guest network should result in a hash sum mismatch anyway). The workaround previous students used to install software was to connect a device to their phone's hotspot.

You can either add this connection through the settings GUI or use nmcli(1).

### Desktop environment problems
Students have had a poor UX with the desktop environment on the Pis. Applications take long to load and are sometimes unresponsive. Using Thunderbird on rpi504 crashed the system and also broke GDM.

To avoid using the GUI, it's easier to ssh into the Pis with your laptop. If you want to use the Pi directly, you can also switch to a text-based virtual console with <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>F1</kbd> through <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>F6</kbd>.

We also installed [aerc](https://aerc-mail.org/) as a mail client on rpi503 and rpi506 to avoid having to use a GUI to compose and read emails.

## Future plans
* Rebuild BIND9 with libidn2.
* Fix the ION configuration on the gateways.
  * DTPC did not work with the existing complex configuration. Since we were short on time, we set up a simple configuration using TCP as the CLA. This simple configuration can be deleted once the more complex one is fixed.
* Enable BPSec between the gateways.
* Add another Pi to serve as an Earth ground station. Earth gateway and Earth ground station use TCP as their convergence layer protocol. Earth ground station and Mars gateway use LTP as their CL protocol.
* Set up an automated testing system. The ideal goal is to have a test suite that will run every test before a PR is accepted into bpmail's `main` branch.
* Set up delay and loss mechanisms to simulate deep space links. This should be easy to configure such that the test suite can perform the same tests at different conditions.
* Set up DNSSEC.
* Set up SPF, DKIM, DMARC, and ARC.
* Enable the usage of different mail servers on the gateways, namely, Postfix and OpenSMPTD.
  * We should be able to run the test suite to make sure bpmail works with multiple MTAs. It will also help us confirm that the [[configuration|configuration]] described in our documentation works correctly.
* Use a more diverse set of operating systems for the gateways (viz., nodes running bpmail).
  * bpmail's simple regression tests are also ran on FreeBSD. ION also supports a wider range of platforms like Solaris (we can use some Illumos distro, though we'll need to find different hardware since ARM isn't supported).
* Proper isolation. Put one world's Pis on a different subnet and use different VLANs.
  * May want to delay this since it makes the other plans above more difficult.
* More celestial bodies. With more Pis, we can also simulate the Moon.