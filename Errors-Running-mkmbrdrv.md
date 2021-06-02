_This is a page for errors that I encountered enroute to my NoMachine Terminal Server setup as documented [here](https://github.com/Thinstation/thinstation/wiki/Building-ThinStation-for-booting-off-SSD-(Goal:-NoMachine-Thin-Clients))._

I got a number of errors running the `mkmbrdrv` command, including...

`blockdev: ioctl error on BLKRRPART: Device or resource busy`

`mount: /tmp/mkmbrdrv.yH4: special device /dev/sdc1 does not exist.`

In most cases, removing the USB drive, and reinserting it in a different slot did the trick. I did have one bad USB drive, so make sure you have several on hand. I don't know what caused the 'mount' error, because running the fdisk command again gave the same output. Below is the output after a successful write to the USB drive.

--- 

### Local-Install
