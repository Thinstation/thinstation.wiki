# Environment: 
* Small school with ~ 35 aging computers, about 10 of those are for staff.
* Currently trying to keep up with updates and normal hiccups on a Windows environment.
* Server: Dell r710, 64G RAM, RAID, XCP-NG host; managed over Xen Orchestra

# Target:
* A VM running Linux Mint Cinnamon 20.4 and NoMachine NX Terminal Server
* Clients (aforementioned aging computers) booting ThinStation from a small SSD, with all NoMachine Client options baked in, leaving no options except choosing another boot device at BIOS. 

# Steps:
* Cloned thinstation.git per 'Getting Started.' onto my ThinkPad W520 (16G RAM, Core i7, OS and home on an SSD, but the Thinstation build environment on an HDD...it was a little slow. My OS is Linux Mint 19.2) [Note: as of this takes 11.7 GB of space.]

`git clone --depth 1 git://github.com/Thinstation/thinstation.git`

`cd thinstation`

`./setup-chroot`

Went with the default config for the first round:

`cd /build`

`./build --savedir`

Per the '[Deployment Page](https://github.com/Thinstation/thinstation/wiki/Deployment#booting-with-syslinux)', 

`fdisk -l |grep -e "Disk /"` (my USB thumb drive is on /dev/sdc)

'mkmbrdrv -o /build/boot-images/syslinux -p d:0:boot /dev/sdc'


>All data on the selected device is about to be overwritten!

>Are you sure you want to do this?

>y

>Clearing Head and Tail of Drive

>2+0 records in

>2+0 records out

>2097152 bytes (2.1 MB, 2.0 MiB) copied, 0.0533016 s, 39.3 MB/s

>32+0 records in

>32+0 records out

>16384 bytes (16 kB, 16 KiB) copied, 0.0433306 s, 378 kB/s


>Creating Partitions

> ID Type       MBytes Label                                   

>===================================================

>  1 fat32        15263 boot                                    


>Formating Partitions

>mkfs.fat 4.1 (2017-01-24)

>mkfs.fat: warning - lowercase labels might not work properly with DOS or Windows


>Installing Master Boot Record

>1+0 records in

>1+0 records out

>440 bytes copied, 0.0252491 s, 17.4 kB/s

>mount: /tmp/mkmbrdrv.Fku: special device /dev/sdc1 does not exist.

>

>Copying in the Overlay Directory

>Copying lib.squash      to /tmp/mkmbrdrv.Fku/boot                     100% Complete

>Copying initrd          to /tmp/mkmbrdrv.Fku/boot                     100% Complete

>Copying vmlinuz         to /tmp/mkmbrdrv.Fku/boot                     100% Complete

>

>Syncronizing the disk

>Progress 100% at   164K Per Second

>

>Installing Bios Bootloader

>extlinux: not a fat, ntfs, ext2/3/4, btrfs, xfs or ufs1/2 filesystem: /tmp/mkmbrdrv.Fku/boot/syslinux

