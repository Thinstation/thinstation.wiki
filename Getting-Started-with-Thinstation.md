First of all you have to set up a Thinstation build environment for boot images. You can choose between either
* a pre-configured, dedicated Linux installation called “DevStation” and
* a standard Linux installation of your choice that meets a few requirements (e.g. git).

# Install the DevStation Image
Use of the DevStation image is not required to use the thinstation build system. It's a nice place to start, as it helps establish the work flow for building embedded linux images.

You can obtain the installer disc for the DevStation image at sourceforge.net.  
[https://sourceforge.net/projects/thinstation/files/latest/download](https://sourceforge.net/projects/thinstation/files/latest/download)
## Create a new virtual machine
Allthough it is possible to install the DevStation image onto real hardware. Most find it considerably faster to develop on a workstation capable of hosting multiple virtual machines(Servers, Clients and other Net Appliances).
### Specs:
Type: Custom  
Compatibility: Default  
Installer disc: Installer disc dowloaded from sourceforge.net ex. TS-5.4.0-Installer-0321.iso  
Guest OS: Linux  
Verstion: Other Linux 2.6.x kernel 64-bit  
Name: DevStation  
Location: Default  
Processors: 1 (Enable PAE)  
Cores: 2  
Memory: 2gb  
Network Connection: Bridged  
SCSI Controller: Default  
Disk: Default  
Disk Type: Default  
Maximum disk size: 20gb for a shallow single branch checkout. 40+ for deep history and branch comparison.  
Store virtual disk as a single file!  
Disk File: Default  
###Installation:
1. Power on Virtual machine.
2. Select "Installer for DevStation" menu option.  
    Syslinux will load a little over 100mb into memory.
3. Read all notes shown after startup. Select OK.
4. Select Disk to use for installation. Select OK.
5. Select native resolution of the display. Select OK.
6. Select your time zone. Select OK.
7. Select your locale(language, symbols and keyboard layout). Select OK.
8. Confirm all warnings.  
    The installer will download a bootable OS image and several gigabytes via git.
9. Read all notes shown after installation. Select OK, to acknoledge each one.
    Remove the CD when instructed to do so. click OK to reboot.

###First Boot:
The system should automaticly boot the 'Standard' image upon rebooting within a 15 second timeout. A 'Backup' image is available in the instance that a web update is defective, or a local build of the DevStation image does not behave as expected.

###Building Your First Image:
Click the following sequence. 

Start -> DevStation -> Build  

This will build a default image that is bootable in a virtual machine. The image will have the following software packages by default.  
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
