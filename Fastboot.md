# Fastboot - What does it do? How does it help?

Simply put, fastboot attempts to defer as much of the file system as it can during the initial kernel and initrd loading.

This is a multi-step process. Some of it happens during build. The final desired file system is divided in two. The first part is all the essential bins, libs and configuration information that is needed to bring the system up to a point where it can load the remainder of the file-system from the original source medium, such as the network, CD or HD. The second part is a mangled(truly) pile of remainder. It contains all the high level user libs for applications and gui's, Xorg and assets galore. 