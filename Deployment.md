## Introduction
You have to decide which **medium** and appropriate **boot loader** a thin client will use to load the Thinstation boot image (“deployment”). You have three options:

1. [[CD/DVD|Deployment#booting-from-cd]] with [ISOLINUX][]
2. [[Removable media or internal storage devices|Deployment#booting-with-syslinux]] with [SYSLINUX][]
3. [[Network|Deployment#booting-from-network-via-pxe]] with [PXELINUX][]

[ISOLINUX]: http://www.syslinux.org/wiki/index.php/ISOLINUX
[SYSLINUX]: http://www.syslinux.org/wiki/index.php/SYSLINUX
[PXELINUX]: http://www.syslinux.org/wiki/index.php/PXELINUX

A comparison:

Medium  | CD/DVD | removable media | internal storage devices | network 
:-------|:---------|:--------------------------|:-----------------|:----
**Initial setup effort** | very low | low | medium | (very) high 
**effort of boot image update** | medium | medium | high | low 
**massive parallel booting** | no problem | no problem | no problem | network bottleneck 

Please note that the way of deploying Thinstation is independant of its configuration. For example you can boot Thinstation from CD and load configuration details over the network.

## Booting from CD
A very easy way to boot Thinstation is from CD or DVD.

### Pros and Cons
**Pro:** little setup required (only BIOS/UEFI); reliable boot process

**Con:** tedious process of (erasing and) writing an optical medium; does not scale (work well) for lots of thin clients (lots of CDs have to be written)

### How to
Set `param bootimages "iso"` in `build.conf` and rebuild Thinstation. Then fetch the  [ISO](https://en.wikipedia.org/wiki/ISO_9660) image file `thinstation.iso` from the subdirectory `build/boot-images/iso`  of you build environment and write it onto a CD or a DVD using any available CD/DVD writing application. Now put this CD/DVD into the thin client optical drive and boot from it. On the first boot you have to change your BIOS/UEFI settings accordingly.


## Booting with SYSLINUX
If you plan to boot from either removable media or internal storage devices you will probably be using the same bootloader: [SYSLINUX][]. Although there are other bootloaders available (e.g. [GRUB](http://www.gnu.org/software/grub/)) it is best to start with SYSLINUX because of its simplicity.

### Pros and Cons
**Pro:** little setup required (only BIOS/UEFI); reliable boot process; scales (works) well for lots of thin clients if you have a stable boot image in place

**Con:** tediuous process of writing the boot image to the drive (USB stick, Compact Flash card, SD card, hard disk)

### How to
1. Set `param bootimages "syslinux"` in `build.conf` and rebuild Thinstation. 
2. In the meantime get and prepare your drive. Create a [FAT16 or FAT32](https://en.wikipedia.org/wiki/File_Allocation_Table) type partition and format it accordingly. Don't forget to set the boot flag. Finally mount the newly created partition (e.g. `/dev/sdb1`).
3. Then fetch the files from the subdirectory `build/boot-images/syslinux/boot` of you build environment, copy them onto your mounted partition and unmount it.
4. For a Linux machine now run: `syslinux --install /dev/sdb1` where `/dev/sdb1` is the device name of your target partition (see above, change if necessary).
5. Put your drive (back) in the thin client and boot from it. On the first boot you have to change your BIOS/UEFI settings accordingly.

## Booting from network via PXE
Although there are other ways of booting Thinstation from network the easiest and most common methode is by using [PXE](https://en.wikipedia.org/wiki/Preboot_Execution_Environment). 
PXE is implemented in virtually every modern networking card (including onboard devices on mainboards). Thus it is very likely that your thin client supports PXE booting.

### Pros and Cons
**Pro:** on the client side almost no setup (only BIOS/UEFI) and no storage device is required 

**Con:** in your network a set of services (DHCP, TFTP) is required that is not trivial to set up; does not scale (work well) for lots of thin clients (the delivering server is a bottleneck)