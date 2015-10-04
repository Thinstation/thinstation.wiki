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

### Enabling
Nevertheless the *default* configuration can be overwritten at *boot* time to allow for a specialized behaviour for each thin client. These settings are delivered through the network (for exception see [[here|Configuration#Notes]]).
To allow boot time configuration, enable the `ts-classic` package and disable `networkmanager` and `udisks-glue` packages in your `build.conf`, set `NET_FILE_ENABLED=On` in your `thinstation.conf.buildtime` and rebuild your boot image.

###  How and where to fetch the files
There are three ways of fetching the config files:

1. Over **TFTP**: By default boot images request configuration files from a subdirectory `ts5.4` of the TFTP root directory. (Settings: `NET_FILE_METHOD=tftp` in `thinstation.conf.buildtime` and `param basepath ts5.4` in `build.conf`)
2. Over **HTTP**: After setting `NET_FILE_METHOD=wget` in `thinstation.conf.buildtime` boot images request configuration files from a directory (URL prefix) specified in `param baseurl` in `build.conf`.
3. Over **SCP**: This can only be used if the `ssh` package is included in `build.conf`. After setting `NET_FILE_METHOD=scp` boot images request configuration files from a directory (specified in `param basepath` in `build.conf`) on the TFTP server (or `NET_FILE_ALTERNATE` if defined) as user `NET_FILE_USER`. Note that all `NET_` directives need to be set in `thinstation.conf.buildtime`.

### Configuration files and their scope
You can adress several sets of devices:

- **The whole network.** A file named `thinstation.conf.network` will be read by all Thinstation clients. In a file named `thinstation.hosts` you can define a mapping from MAC adresses to hostnames and **groups**.
- **A certain group of devices.** All devices that are part of a certain group (see above) will read their matching `thinstation.conf.group-groupname` files (in the order the groups appear in `thinstation.hosts`). Example: `thinstation.conf.group-terminalserver1`
- **A certain hostname.** A file named `thinstation.conf-hostname` will only be read by the thin client with the exact same hostname, set either via DHCP or `thinstation.hosts`. Example: `thinstation.conf-client1`
- **A certain IP adress.** A file named `thinstation.conf-IPaddress` will only be read by the thin client with the exact same IP address. Example: `thinstation.conf-192.168.0.55`
- **A certain [MAC address](https://en.wikipedia.org/wiki/MAC_address).** A file named `thinstation.conf-MACaddress` will only be read by the thin client with the exact same MAC address. Example: `thinstation.conf-005004AABBCC`

### Notes
**All client configuration is done in `thinstation.conf.*` files** (unless you change `param basename` to something else than `thinstation`). It is possible to have multiple such files, that are all downloaded and read in the order of mention [[above|Configuration#configuration-files-and-their-scope]], except for `thinstation.conf.buildtime`, which is built into the image and read first. So a client will start with whatever (defaults) you had defined in `thinstation.conf.buildtime` when you built the image. During boot it will look for `thinstation.conf.network`, then `thinstation.hosts`, and so on down the list above. Values read from any matching conf files will be retained if they are not overwritten by values from subsequent conf files.

You have a final (and thus overruling) option to store a configuration file on some local device. If you correctly configure the `STORAGE_PATH` setting then your boot image will look for `thinstation.profile/thinstation.conf.user` below that path.

Last but not least: Configuration options will not take effect unless the corresponding package/option is built into the image. For example, defining an ICA session (`SESSION_#_TYPE=ica`) in a config file won’t help you if you didn’t include the ICA package in `build.conf`.