## What is DevStation?
DevStation is the name of a pre-configured Linux system primarily used for building Thinstation boot images. Use of DevStation is not required to use the Thinstation build system, but it's a nice place to start, as it helps establish the work flow for building boot images.

## Where to get it
You can obtain DevStation by downloading the installer disc at <http://sourceforge.net/projects/thinstation/files/latest/download>.

## Installing DevStation
Allthough it is possible to install the DevStation image onto real hardware, most find it considerably faster to develop on a workstation capable of hosting multiple virtual machines (servers, clients and other net appliances).

### Specifications for creating a new virtual machine

Option | Value
-------|------
Type: | Custom  
Compatibility: | Default  
Installer disc: | Installer disc image dowloaded from sourceforge.net (see above)
Guest OS: | Linux  
Verstion: | Other Linux 2.6.x kernel 64-bit  
Name: | DevStation  
Location: | Default  
Processors: | 1 (Enable PAE)  
Cores: | 2  
Memory: | **minimal value 2 GiB**
Network Connection: | Bridged  
SCSI Controller: | Default  
Disk: | Default  
Disk Type: | Default  
Maximum disk size: | 20 GB for a shallow single branch checkout. \> 40 GB for deep history and branch comparison.  
Disk File: | Default (Store virtual disk as a single file!)

### Installation steps
1. Power on Virtual machine.
2. Select "Installer for DevStation" menu option. Syslinux will load a little over 100 MB into memory.
3. Read all notes shown after startup. Select OK.
4. Select Disk to use for installation. Select OK.
5. Select native resolution of the display. Select OK.
6. Select your time zone. Select OK.
7. Select your locale(language, symbols and keyboard layout). Select OK.
8. Confirm all warnings. The installer will download a bootable OS image and several GB via Git.
9. Read all notes shown after installation. Select OK, to acknoledge each one. Remove the CD when instructed to do so. click OK to reboot.

## Booting
The system should automaticly boot the “Standard” image upon rebooting within a 15 second timeout. A “Backup” image is available in the instance that a web update is defective or a local build of the DevStation image does not behave as expected.

## Building Your First Image
Click the following sequence: *Start › DevStation › Build*

This will build a default image that is bootable in a virtual machine. The image will include the following software packages:
* XFWM4 - Window manager
* Chromium - Web browser
* NetworkManager - Networking stack
* Gnome media packages and plugins
* Xorg drivers for most vendors **(Not the kernel modules though!)**
* FreeRDP - Remote access application
* Open VM Tools - copy & paste
* Terminal - shell utility
* Thunar - file manager
* Samba - smb client
* CUPS - printing system
* All available time zones
* All available locales

## What’s next?
Please read on [[here|Getting-Started-with-Thinstation#whats-next]].