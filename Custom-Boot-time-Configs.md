### Prerequisites
***

In an effort to speed up booting for systems and networks that don't require it, _thinstation clients do not request conf files during boot_ by default. To enable boot-time configuration of thinstations, you must enable and disable the following packages in your `build.conf`:

**enable**

 * ts-classic

**disable**

 * networkmanager
 * udisks-glue

### Configuration
***

#### `build.conf`

`param defaultconfig`

- Specifies the full name of the configuration file to use during build (provides built-in image defaults)

`param basename`

- Specifies the base name of requested conf files; the default is `thinstation` This allows you to change the name of configuration files from the default _thinstation_.conf.\<something\> to _your-awesome-basename_.conf.\<something\>.

`param basepath`

- This is the path to conf files on your server. It is used when `NET_FILE_METHOD` is set to either `tftp` or `scp`.

`param baseurl`

- This is the url to conf files on your server. It is used when `NET_FILE_METHOD` is set to either `wget`.

#### `thinstation.conf.buildtime`

`NET_FILE_ENABLED=[On|Off]`

- Turn boot-time fetching of conf files on or off

`NET_FILE_METHOD=[tftp|scp|wget]`

- protocol to use to fetch conf files. Note that `scp` can only be used if the `ssh` package is included in `build.conf`

`NET_FILE_USER=[username]`

- Only required if `NET_FILE_METHOD` is `scp`. This is the user to connect to the ssh server as.

`NET_FILE_ALTERNATE=[servername|IP address]`

- The default server used to fetch conf files from is the tftp server specified in DHCP. This option allows you to specify an alternate server to fetch the conf files from.

### Request Order
***
All client configuration is done in a `thinstation.conf.<something>` file. It is possible to have multiple `thinstation.conf.<something>`s. Each file that is found is downloaded (except for `thinstation.conf.buildtime`, which is built into the image) and then the client looks for the next file in the list. So a client will start with whatever you had defined in `thinstation.conf.buildtime` when you built the image; during boot it will look for `thinstation.conf.network`, then `thinstation.hosts`, and so on down the list in the following order:

**Read during build** (provides defaults for the image)

1. `thinstation.conf.buildtime`

**Read during boot** (each successive matching conf overrides previously defined settings)

1. `thinstation.conf.network`
1. `thinstation.hosts` (contains host, MAC, and group mappings, not config options)
 1. `thinstation.conf.group-<groupname>` (\<groupname\> must first be specified in `thinstation.hosts`. Group conf files are read in the order they appear in `thinstation.hosts`.)
1. `thinstation.conf-<hostname>` (e.g. thinstation.conf-my_pc)
1. `thinstation.conf-<IP ADDRESS>` (e.g. thinstation.conf-192.168.1.2)
1. `thinstation.conf-<MAC ADDRESS>` (e.g. thinstation.conf-112233445566)
1. `$STORAGE_PATH/thinstation.profile/thinstation.conf.user` (locally stored configuration. $STORAGE_PATH is a conf file option)

#### Notes

- `thinstation.conf.buildtime` is part of the Thinstation distribution; it only gets read when the boot image is first created. The directives in this file become the defaults for Thinstation clients.
- Every conf file that is read will overwrite the values defined in previously read conf files.
- conf files are _not_ mutually exclusive, so values read from any matching conf files will be retained if they are not explicitly overwritten.
- `$STORAGE_PATH/thinstation.profile/thinstation.conf.user` is stored on local media. Since it is read least, its configuration directives override ALL other conf files directives. The client will only know to look for this file if the STORAGE_PATH setting is correctly configured.
- You can have multiple groups associated with each host (see `thinstation.hosts.example` for an example of how to do this).
- Configuration options will not take effect unless the corresponding package/option is built into the image. For example, defining an ICA session (`SESSION_#_TYPE=ica`) in a config file won't help you if you didn't include the ICA package in build.conf.

(Edited/updated for thinstation 5.1 by John Bulcher. The original text was contributed by B.J. Kramer - bj AT rentec com, and can be found here: <http://thinstation.sourceforge.net/faq.html>)