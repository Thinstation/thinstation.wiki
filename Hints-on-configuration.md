Make sure not to include too many fonts in your build. Also Firefox and Java are extremely RAM demanding.

A word of advise: Use a sensible thinstation.conf.buildtime. If TS somehow fails to find any other config file, all it has to fall back onto is thinstation.conf.buildtime, so it better make sense. Make it as simple as possible in the beginning, and then fine tune it and make it more complete once it basically works.

The client images can be found in the boot-images/<type> directories (where type = initrd, isolinux, pxelinux & syslinux)
