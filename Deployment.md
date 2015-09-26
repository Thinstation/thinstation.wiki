## Introduction
You have to decide which medium and appropriate boot loader a thin client will use to load the Thinstation boot image? We call this boot process deployment. You have three options:

1. [[CD/DVD|Deployment#Booting from CD]] with [ISOLINUX][]
2. [[Removable media or internal storage devices|Deployment#Booting with SYSLINUX]] with [SYSLINUX][]
3. network with [PXELINUX][]

[ISOLINUX]: http://www.syslinux.org/wiki/index.php/ISOLINUX
[SYSLINUX]: http://www.syslinux.org/wiki/index.php/SYSLINUX
[PXELINUX]: http://www.syslinux.org/wiki/index.php/PXELINUX

**General comparison:**

Medium: | network | internal storage devices | removable media | CD/DVD |
:-------|:---------|:--------------------------|:-----------------|:----|
**Initial setup effort** | (very) high | medium | low | very low |
**effort of boot image update** | low | high | medium | medium |
**massive parallel booting** | network bottleneck | no problem | no problem | no problem |

## Booting from CD
A very easy way to boot Thinstation is from CDs or DVDs.

### Pros and Cons
**Pro:** almost no setup required; reliable boot process

**Con:** tedious process of (erasing and) writing an optical medium; does not scale (work well for lots of thin clients)

### How to
Set `param bootimages "iso"` in `build.conf` and rebuild Thinstation. Then fetch the  [ISO](https://en.wikipedia.org/wiki/ISO_9660) image file `thinstation.iso` from the subdirectory `build/boot-images/iso`  of you build environment and write it onto a CD or a DVD using any available CD/DVD writing application.

## Booting with SYSLINUX
*To be written*

## Booting from network via PXE
*To be written*