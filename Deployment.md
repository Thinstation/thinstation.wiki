## Introduction
You have to decide which medium and appropriate boot loader a thin client will use to load the Thinstation boot image (“deployment”). You have three options:

1. [[CD/DVD|Deployment#booting-from-cd]] with [ISOLINUX][]
2. [[Removable media or internal storage devices|Deployment#booting-with-syslinux]] with [SYSLINUX][]
3. [[Network|Deployment#booting-from-network-via-pxe]] with [PXELINUX][]

[ISOLINUX]: http://www.syslinux.org/wiki/index.php/ISOLINUX
[SYSLINUX]: http://www.syslinux.org/wiki/index.php/SYSLINUX
[PXELINUX]: http://www.syslinux.org/wiki/index.php/PXELINUX

A comparison:

        | CD/DVD | removable media | internal storage devices | network |
:-------|:---------|:--------------------------|:-----------------|:----|
**Initial setup effort** | very low | low | medium | (very) high |
**effort of boot image update** | medium | medium | high | low |
**massive parallel booting** | no problem | no problem | no problem | network bottleneck |

Please note that the way of deploying Thinstation is independant of its configuration. For example you can boot Thinstation from CD and load configuration details over the network.

## Booting from CD
A very easy way to boot Thinstation is from CD or DVD.

### Pros and Cons
**Pro:** almost no setup required (only BIOS/UEFI); reliable boot process

**Con:** tedious process of (erasing and) writing an optical medium; does not scale (work well) for lots of thin clients (lots of CDs have to be written)

### How to
Set `param bootimages "iso"` in `build.conf` and rebuild Thinstation. Then fetch the  [ISO](https://en.wikipedia.org/wiki/ISO_9660) image file `thinstation.iso` from the subdirectory `build/boot-images/iso`  of you build environment and write it onto a CD or a DVD using any available CD/DVD writing application.

## Booting with SYSLINUX
*To be written*

## Booting from network via PXE
Although there are other ways of booting Thinstation from network the easiest and most common methode is by using [PXE](https://en.wikipedia.org/wiki/Preboot_Execution_Environment). 
PXE is implemented in virtually every modern networking card (including onboard devices on mainboards). Thus it is very likely that your thin client supports PXE booting.

### Pros and Cons
**Pro:** on the client side almost no setup (only BIOS/UEFI) and no storage device is required 

**Con:** in your network a set of services (DHCP, TFTP) is required that is not trivial to set up; does not scale (work well) for lots of thin clients (the delivering server is a bottleneck)