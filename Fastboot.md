# Fastboot - What does it do? How does it help?

Simply put, fastboot attempts to defer as much of the file-system as it can during the initial kernel and initrd loading.

This is a multi-step process. 
1. During build. The final desired file-system is divided in two. The first part is all the essential bins, libs and configuration information that is needed to bring the system up to a point where it can load the remainder of the file-system from the original source medium, such as the network, CD or HD. The second part is a mangled(truly) pile of remainder called lib.squash. It contains all the high level user bins and libs for applications, gui's, Xorg and assets galore. 
2. During booting, The remainder of the file-system is transferred from a network location, or loaded into memory from local storage. It is then mounted at /lib.

The main benefit of this approach, is that coming out of the BIOS bootloader, or EFI startup, can be a very slow process. Every byte takes a lot of time to download, or load from disk. Conversely, once the kernel starts, we have a lot of options, and DMA to enable very fast loading from both local and network mediums.

It's a little ugly under the covers, but were dealing with embedded here. Having a file-system that is coherent to a human would be a penalty. If we let go of that requirement, we get to play with some fun new ideas.

Caveats: The base file-system must have enough modules, firmware and configuration to get to the remainder. If your having difficulties getting a stable system, or init fails to complete in the way you expect, try setting param fastboot disabled in build.conf