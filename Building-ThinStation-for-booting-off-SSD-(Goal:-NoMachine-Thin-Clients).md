_These are my notes of the process._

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

I tried this on a ThinkPad W500