ThinStation Supports several booting modes, but there are nuances to each that may not be obvious.

LiveCD mode: This is how most LiveCD's are made from other projects. It entails creating an initrd file that made up of the filesystem and put into a squashfs archive. During boot, this archive is loaded into memory and the system starts it's boot process. Early in the boot, a tmpfs mount is made to and the RO filesystem and tmpfs are merged together to create a RW filesystem. The system then does a switchroot to this new union filesystem and continues execution.

Pros: Easy to make, The OS doesn't need to know about any disks.
Cons: Some overhead related to filesystem lookups, medium boot times

How to use:

In build.conf, make sure that the package overlayfs is included in the build, and that the initrdcmd is set to squashfs\

Initrd mode: This is just a simple initrd mode, where the entire filesystem is compressed into a standard initrd file, and then decompressed during booting.\

Pros: Easy to make, The OS doesn't need to know about any disks. Very fast application launching, as everything is in memory\
Cons: Uses lots of memory during booting to decompress the initrd, long boot times\

How to use:\
In build.conf, make sure that the package overlayfs is 'not' included and the initrdcmd is set to gzip, bzip2 or xz\

Fastboot mode: This is a special mode that only ThinStation offers. It involves breaking the filesystem up into two pieces. A simple initrd that contains only what is necessary to start operation, and a remainder that is loaded during init to fill in everything else that the OS needs to do. It offers two sub-modes, standard and lotsofmem.\

In standard mode, during build critical libs and bins are moved to the fastboot subdir of the filesystem and their original locations are replaced with links until /lib is only a pile of links. This mangled filesystem is then compressed into a basic initrd. Everything else that the OS needs is compressed into a squashfs archive. During boot, the initrd is decompressed into memory and execution begins. Early during init, the squashfs archive created earlier is over-mounted from the boot media at /lib and execution continues. We can think of this a switchlib as opposed to the more common switchroot. While the majority of locations within the FS are RW, /lib is RO.\

Pros: Lowest memory usage, fastest booting\
Cons: The OS needs to know where to fetch the squashfs archive, some parts of the FS are RO\

How to use:\
In build.conf, make sure the initrdcmd is set to either gzip, bzip2 or xz and that param fastboot true is set. In thinstation.conf.buildtime, you need a mount entry if booting from removable media or internal storage that mounts the volume label at /boot.\

In lotsofmem mode, we also make a simple initrd, but instead of moving files around, we just break the FS up into two pieces. Much like standard mode, we make a simple initrd from critical files and also produce a squashfs archive for the remaining files. During boot, the squashfs archive is decompressed into memory as opposed to being mounted. This give the benefit of a small initrd file, full FS RW, and fast application loading.\

Pros: second fastest booting, fast application launching\
Cons: The OS needs to know where to fetch the squashfs archive, high memory usage\

How to use:\
In build.conf, make sure the initrdcmd is set to either gzip, bzip2 or xz and that param fastboot lotsofmem is set. In thinstation.conf.buildtime, you need a mount entry if booting from removable media or internal storage that mounts the volume label at /boot.\