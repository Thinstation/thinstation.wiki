# Install the DevStation Image
Use of the DevStation image is not required to use the thinstation build system. It's a nice place to start, as it helps establish the work flow for building embedded linux images.

You can obtain the installer disc for the DevStation image at sourceforge.net.  
[https://sourceforge.net/projects/thinstation/files/latest/download](https://sourceforge.net/projects/thinstation/files/latest/download)
## Create a new virtual machine
Allthough it is possible to install the DevStation image onto real hardware. Most find it considerably faster to develop on a workstation capable of hosting multiple virtual machines(Servers, Clients and other Net Appliances).
### Specs:
Type: Custom  
Compatibility: Default  
Installer disc: Installer disc dowloaded from sourceforge.net ex. TS-5.2.3-Installer-0804.iso  
Guest OS: Linux  
Verstion: Other Linux 2.6.x kernel 64-bit  
Name: DevStation  
Location: Default  
Processors: 1  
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
3. Read all notes shown during startup. Select OK.
4. Select Disk to use for installation. Select OK.
5. Select native resolution of the display. Select OK.
6. Select your time zone. Select OK.
7. Select your locale(language, symbols and keyboard layout). Select OK.
8. Confirm all warnings.  
    The installer will download a bootable OS image and several gigabytes via git.