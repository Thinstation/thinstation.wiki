_This is a page for errors that I encountered enroute to my NoMachine Terminal Server setup as documented [here](https://github.com/Thinstation/thinstation/wiki/Building-ThinStation-for-booting-off-SSD-(Goal:-NoMachine-Thin-Clients))._

I got a number of errors running the `mkmbrdrv` command, including...

`blockdev: ioctl error on BLKRRPART: Device or resource busy`

`mount: /tmp/mkmbrdrv.yH4: special device /dev/sdc1 does not exist.`

In most cases, removing the USB drive, and reinserting it in a different slot did the trick. I did have one bad USB drive, so make sure you have several on hand. I don't know what caused the 'mount' error, because running the fdisk command again gave the same output. Below is the output after a successful write to the USB drive.

--- 

[root@TS_chroot]/build# mkmbrdrv -o /build/boot-images/syslinux -p d:0:boot /dev/sdc
All data on the selected device is about to be overwritten!
Are you sure you want to do this?
y

Clearing Head and Tail of Drive
2+0 records in
2+0 records out
2097152 bytes (2.1 MB, 2.0 MiB) copied, 0.120936 s, 17.3 MB/s
32+0 records in
32+0 records out
16384 bytes (16 kB, 16 KiB) copied, 0.0120873 s, 1.4 MB/s


Creating Partitions
 ID Type       MBytes Label                                   
===================================================
  1 fat32        14999 boot                                    

Formating Partitions
mkfs.fat 4.1 (2017-01-24)
mkfs.fat: warning - lowercase labels might not work properly with DOS or Windows

Installing Master Boot Record
1+0 records in
1+0 records out
440 bytes copied, 0.015632 s, 28.1 kB/s

Copying in the Overlay Directory
Copying lib.squash      to /tmp/mkmbrdrv.yzU/boot                     100% Complete
Copying initrd          to /tmp/mkmbrdrv.yzU/boot                     100% Complete
Copying vmlinuz         to /tmp/mkmbrdrv.yzU/boot                     100% Complete

Syncronizing the disk
Progress 100% at 10702K Per Second

Installing Bios Bootloader
/tmp/mkmbrdrv.yzU/boot/syslinux is device /dev/sdc1
