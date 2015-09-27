## Introduction

Thinstation can be tailored to a variety of use cases by changing its configuration and then [[rebuilding|Getting-Started-with-Thinstation#building-a-boot-image]] the boot image.

To allow for a certain degree of flexibility Thinstation can be configured at build time&mdash;all files need to be in your `build` directory for that&mdash;and later at boot time.


## Build time configuration
The most basic part of build time configuration is about hardware support. Most of it is included in a [[machine profile|Machine-profiles]] suitable for your thin client hardware.

Two main questions are important here:
- Which **applications** are part of the boot image? This is defined in a file called `build.conf`.
- How are these applications **configured by default**? This is defined in a file called `thinstation.conf.buildtime`. Thinstation usually is used to drive a mass of thin clients that share some configuration details. These common settings can be made default at build time to increase fault tolerance. 


## Boot time configuration
Note that the *default* configuration (see above) can be overwritten at *boot* time to allow for a specialized behaviour. Individual settings for a thin client are usually delivered through the network.

In *classic* mode Thinstation thin clients look for special configuration files in a subdirectory `conf` of the TFTP root directory. In there you can adress several sets of devices:
- The whole network. A file named `thinstation.conf.network` will be read by all Thinstation clients. In a file named `thinstation.hosts` you can define a mapping from MAC addresses to hostnames and **groups** (see below).
- A certain hostname. A file named `thinstation.conf-hostname` will only be read by the thin client with the exact same hostname. Example: `thinstation.conf-client1`
- A certain IP adress. A file named `thinstation.conf-IPaddress` will only be read by the thin client with the exact same IP address. Example: `thinstation.conf-192.168.0.55`
- A certain [MAC address](https://en.wikipedia.org/wiki/MAC_address). A file named `thinstation.conf-MACaddress` will only be read by the thin client with the exact same MAC address. Example: `thinstation.conf-005004AABBCC`
- A certain group of devices. All devices that are part of a certain group (see above) will read their matching `thinstation.conf.group-groupname` file. Example: `thinstation.conf.group-terminalserver1`

For now see [[here|Custom-Boot-time-Configs]] for more details.

*To be continued …*