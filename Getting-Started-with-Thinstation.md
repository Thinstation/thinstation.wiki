## Choosing a build environment
First of all you have to set up a **[Thinstation](https://github.com/Thinstation/thinstation/wiki) build environment** for boot images. You can choose between either
* a pre-configured, dedicated Linux installation called **[[“DevStation”|DevStation setup]]** and
* a **standard Linux installation** of your choice that meets a few requirements (e.g. git). See below for further instructions.


## Cloning the Thinstation Git repository
Let’s assume you chose the second option from above. Then you need a reasonably modern Linux installation with [Git](http://git-scm.com/) installed.

Start up a shell window and run:

    git clone --depth 1 git://github.com/Thinstation/thinstation.git -b 5.4-Stable

This will clone the current stable Thinstation branch into a newly created directory `thinstation`.

## Building a boot image
Enter the [chroot](https://en.wikipedia.org/wiki/Chroot) building environment:
```
cd thinstation
./setup-chroot
```
This will take a few seconds. You will end up reading the file [`README.md`](https://github.com/Thinstation/thinstation/blob/5.4-Stable/README.md). Leave the pager application by pressing `q`. 

Let’s move on with building your first Thinstation boot image:
```
cd build
./build
```
This will again take some time (up to a few minutes, depending on your system). In the subdirectory `boot-images` three flavours of boot images get created. You could now go and [[boot|Getting Started with Thinstation#Deployment]] either of these images, but they probably will be of no real use to you, because the standard configuration will not suite your needs.

## What’s next?
After having seen how to build Thinstation boot images, it is time for you to adapt the configuration to your requirements. This involves
* deciding how to **deploy** Thinstation (how to boot up your thin clients),
* analysing the **target hardware** (where your boot image is intended to be run on),
* choosing the **[[applications|Applications]]** (or protocols) to be used by the end user and
* for each application defining the **parameters** (details on how it should operate).

### Deployment
You have to decide which medium and appropriate boot loader a thin client will use to load the Thinstation boot image?
* [[CD/DVD|Booting from CD/DVD]] with [ISOLINUX][]
* Removable media or internal storage devices with [SYSLINUX][]
* network with [PXELINUX][]

Comparison of these options:

Medium: | network | internal storage devices | removable media | CD/DVD |
:-------|:---------|:--------------------------|:-----------------|:----|
**Initial setup effort** | (very) high | medium | low | very low |
**effort of boot image update** | low | high | medium | medium |
**massive parallel booting** | network bottleneck | no problem | no problem | no problem |

### Machine profiles
Thinstation uses so called **machine profiles** to represent hardware configurations. There are a couple of [predefined machine profiles](https://github.com/Thinstation/thinstation/tree/5.4-Stable/ts/build/machine), but you probably have to [[create your own|Machine profiles]].

*More to follow soon…*

[ISOLINUX]: http://www.syslinux.org/wiki/index.php/ISOLINUX
[SYSLINUX]: http://www.syslinux.org/wiki/index.php/SYSLINUX
[PXELINUX]: http://www.syslinux.org/wiki/index.php/PXELINUX