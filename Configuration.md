## Introduction

Thinstation can be tailored to a variety of use cases. To allow for a certain degree of flexibility Thinstation can be configured at build time *and optionally* later at boot time.


## Build time configuration
The most basic part of build time configuration is about **hardware support**. Most of it is included in a **[[machine profile|Machine-profiles]]** suitable for your thin client hardware.

The **applications** included in the boot image are defined in a file called [[build.conf|build.conf]].

Thinstation is typically used to drive a mass of thin clients that share some configuration details. To increase fault tolerance and minimize individual configuration these **common runtime settings** can be **made default at build time** in a file called `thinstation.conf.buildtime` (by default, the name is set in `param defaultconfig`).

**A word of advise:** Use a sensible `thinstation.conf.buildtime`. If Thinstation somehow fails to find any other config file, all it has to fall back onto is `thinstation.conf.buildtime`, so it better make sense. Make it as simple as possible in the beginning, and then fine tune it and make it more complete once it basically works.

All files mentioned above need to be located in your `build` directory. You also need to [[rebuild|Getting-Started-with-Thinstation#building-a-boot-image]] the boot image to make changes effective.


## Boot time configuration
To speed up booting for systems and networks that don’t require it, Thinstation clients stick to the default build time configuration (see above) by default.

Nevertheless the *default* configuration can be overwritten at *boot* time to allow for a specialized behaviour for each thin client. These settings are delivered through the network.

To allow boot time configuration, enable the `ts-classic` package and disable `networkmanager` and `udisks-glue` in your `build.conf`.

Boot images built after that by default request configuration files in a subdirectory `conf` of the TFTP root directory. In there you can adress several sets of devices:
- **The whole network.** A file named `thinstation.conf.network` will be read by all Thinstation clients. In a file named `thinstation.hosts` you can define a mapping from MAC adresses to hostnames and **groups** (see below).
- **A certain hostname.** A file named `thinstation.conf-hostname` will only be read by the thin client with the exact same hostname. Example: `thinstation.conf-client1`
- **A certain IP adress.** A file named `thinstation.conf-IPaddress` will only be read by the thin client with the exact same IP address. Example: `thinstation.conf-192.168.0.55`
- **A certain [MAC address](https://en.wikipedia.org/wiki/MAC_address).** A file named `thinstation.conf-MACaddress` will only be read by the thin client with the exact same MAC address. Example: `thinstation.conf-005004AABBCC`
- **A certain group of devices.** All devices that are part of a certain group (see above) will read their matching `thinstation.conf.group-groupname` file. Example: `thinstation.conf.group-terminalserver1`

For now see [[here|Custom-Boot-time-Configs]] for more details.

*To be continued …*