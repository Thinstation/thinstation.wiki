### Build on your own succinct Linux Release
  
The build.conf file supports a new directive in 5.x to complement module, package, pkg, firmware and param. It's called "machine" and it is supposed to satisfy kernel module, Xorg driver and other hardware dependencies for a particular hardware platform. The machine files are placed in the *machine/* folder. You can add multiple machines to build.conf to accommodate multiple hardware profiles.

Your first challenge is determining which modules (drivers) you need to add to your machine profile. Remember TS is a minimalist distro, so it takes more interaction from you than a typical fat include-everything-and-the-kitchen-sink type of ditro. Running Linux 3.x and x.org 7.x in 64 MB diskless comes with a little effort, but TS makes it easy enough.

It's done like this:

-   Add *package extensions* to build.conf, as well as any potential Xorg targets that may be used by a platform. 
-   Build using the command: *./build --allmodules*. This generates a rather big image with everything driverwise.
-   Boot the client with this image and run *hwlister.sh* included in *package extensions*. This will generate one, two or three files. If you are running a tftp server they'll automatically get uploaded. Otherwise they'll be in / on the TS client and you'll have to transfer them manually by a USB stick or network.
    1. *module.list* (always)
    2. *vbe\_modes.list* (probably)
    3. *firmware.list* (maybe).
-   On your build computer, go to the *machine/* directory and make a
    new directory ("myPC”) and put the recovered files there.
-   Edit build.conf and add *machine myPC* (and remove *package
    extensions* if you like)
-   Rebuild the image without the --allmodules option: just *./build*

That's it! Now you have a much slimmer image for that exact hardware profile. You can have several machines defined in build.conf to have one boot image that covers several hardware profiles.

Make sure not to include too many fonts in TS. Also Firefox and Java are extremely RAM demanding.

A word of advise: Use a sensible thinstation.conf.buildtime. If TS somehow fails to find any other config file, all it has to fall back onto is thinstation.conf.buildtime, so it better make sense. Make it as simple as possible in the beginning, and then fine tune it and make it more complete once it basically works.

The client images can be found in the boot-images/<type> directories (where type = initrd, isolinux, pxelinux & syslinux)
