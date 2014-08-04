### Build on your own box

First get Thinstation from
[sourceforge](http://downloads.sourceforge.net/thinstation/Thinstation-2.2.2d.tar.gz).

The build.conf file has unit type new to TS-5 to complement module,
package, pkg, and param. It's called "machine" and this is supposed to
include a hardware driver list for a particular computer platform. The
machine files are placed in the *machine/* folder. You can add multiple
machines to build.conf to accommodate multiple hardware profiles.

Your first problem is to find out which modules (drivers) you need to
add to your machine file. Remember TS is a minimalist distro so it takes
more interaction from you than a typical fat
include-everything-and-the-kitchen-sink type of ditros. Running Linux
3.x and x.org 7.x in 64 MB diskless comes at a price.

It's done like this:

-   Add *package extensions* to build.conf and adjust build.conf as you
    like.
-   Build using the command: *./build --allmodules*. This generate a
    rather big image with everything driverwise.
-   Boot the client with this image and run *hwlister* included in
    *package extensions*. This will generate one, two or three files:
    *module.list* (always), *vbe\_modes.list* (probably) and
    *firmware.list* (maybe). If you are running a tftp server they'll
    automatically get uploaded. Otherwise they'll be in / on the TS
    client and you'll have to transfer them manually by a USB stick or
    whatever.
-   On your build computer, go to the *machine/* directory and make a
    new directory ("myPC”) and put the recovered files there.
-   Edit build.conf and add *machine myPC* (and remove *package
    extensions* if you like)
-   Rebuild the image without the --allmodules option: just *./build*

That's it. Now you have a much slimmer image for that exact hardware
profile. You can have several machines defined in build.conf to have one
boot image to cover several hardware profiles.

Make sure not to include too many fonts in TS. Also Firefox and Java are
extremely RAM demanding.

A word of advise: DO use a sensible thinstation.conf.buildtime. If TS
somehow fails to find any other config file, all it has to fall back
onto is thinstation.conf.buildtime, so it better make sense. Make it as
simple as possible in the beginning, and then fine tune it and make it
more complete once it works with a basic setup.

The client images can be found in the boot-images/<type> directories
(where type = etherboot, initrd, iso, loadlin, pxe & syslinux)
