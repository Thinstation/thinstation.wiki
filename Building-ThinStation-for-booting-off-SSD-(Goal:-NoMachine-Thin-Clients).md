_These are my notes of the process, sans the dead-ends that I went down before figuring out my mistakes._

### Environment: 
* Small school with ~ 35 aging computers, about 10 of those are for staff.
* Currently trying to keep up with updates and normal hiccups on a Windows environment.
* Server: Dell r710, 64G RAM, RAID, XCP-NG host; managed over Xen Orchestra

### Target:
* A VM running Linux Mint Cinnamon 20.4 and NoMachine NX Terminal Server
* Clients (aforementioned aging computers) booting ThinStation from a small SSD, with all NoMachine Client options baked in, leaving no options except choosing another boot device at BIOS. 

### Steps:
* Cloned thinstation.git per 'Getting Started.' onto my ThinkPad W520 (16G RAM, Core i7, OS and home on an SSD, but the Thinstation build environment on an HDD...it was a little slow. My OS is Linux Mint 19.2) [Note: as of v6.2 this takes 11.7 GB of space.]

`git clone --depth 1 git://github.com/Thinstation/thinstation.git`

`cd thinstation`

`./setup-chroot`

Went with the default config for the first round:

`cd /build`

`./build --savedir --allmodules` [added _--allmodules_ since this will be used on [real hardware](https://github.com/Thinstation/thinstation/wiki/Examples), not VM's

Per the '[Deployment Page](https://github.com/Thinstation/thinstation/wiki/Deployment#booting-with-syslinux)', 

`fdisk -l |grep -e "Disk /"` (my USB thumb drive is on /dev/sdc)

'mkmbrdrv -o /build/boot-images/syslinux -p d:0:boot /dev/sdc'  

I tried this on a ThinkPad W500, and...success! Next step: try trimming out unnecessary packages, and adding the NoMachine NX client.

If you like Nano for text editing, do this in the chroot building environment; I like Neovim, so I did this from another terminal window:

`cd <path-to-environment>`

`sudo nvim build.conf' [sudo isn't needed in the chroot environment]

Removed (commented out):
* VMWare, Virtualbox-4.1, and qemu lines (Machine module list)
* module CIFS
* all language packages except English-US
* package freerdp
* package chrome
* package cups

Added (uncommented):
* package networkmanager (for wifi)
* package nx (NoMachine NX client)
* package custom-idle

To Do/Research:
* NX config 
* wifi config
* Custom-idle
* https://github.com/Thinstation/thinstation/blob/master/ts/build/packages/xdesktop-kiosk/build/conf/50openbox
* https://github.com/Thinstation/thinstation/blob/master/ts/build/Documentation/README.local-install OR https://github.com/Thinstation/thinstation/wiki/Using-the-hdupdate-package
* What about Quickbooks? (Dual-boot? With 8G SATA SSD cards?)


