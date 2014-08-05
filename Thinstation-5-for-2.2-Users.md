Getting started with Thinstation-5 - for Thinstation-2.2.2 users
----------------------------------------------------------------

TS-5 has some differences from your well-known TS-2.2.2 series. The most
significant being a slightly different layout of build.conf. In TS-2.2.2
we could (almost) list all hardware drivers, but with recent kernels the
number of drivers has exploded. Just to list wired NIC drivers would
take \~120 lines.

Therefore hardware drivers are managed differently now. The build.conf
file now has a new unit type to complement module, package, pkg, and
param. It's called "machine" and this is supposed to include a hardware
driver list for a particular computer platform. The machine files are
placed in the *machine/* folder. You can add multiple machines to
build.conf to accommodate multiple hardware profiles.

Your first problem is to find out which modules (drivers) you need to
add to your machine file. It's done like this:

-   Add *package extensions* to build.conf and adjust build.conf as you
    like.
-   Build using the command: *./build --allmodules*. This generate a
    rather big image with everything and the kitchen sink driverwise.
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
image to cover several hardware profiles.

You will notice that your TS-5 image is somewhat bigger than your
current TS-2.2.2 image. That's the price for new kernel, drivers and
Xorg. Make sure not to include too many fonts in TS-5. Also Firefox and
Java are extremely RAM demanding.

A word of advise: DO use a sensible thinstation.conf.buildtime (this
goes also for TS-2.2.2). If TS somehow fails to find any other config
file, all it has to fall back onto is thinstation.conf.buildtime, so it
better make sense.
