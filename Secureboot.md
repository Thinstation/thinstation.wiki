## ThinStation supports booting via EFI, and SecureBoot
In the event that you are booting on a secureboot system, it may be necessary for you to enroll some of the components of ThinStation into your systems security catalog. This is a fairly easy process and it looks much like the following screens. You may want to print out https://www.thinstation.us for reference when going through this process.

The first screen should come up by default when booting ThinStation on a Secureboot system for the first time. Select `OK` to continue, and press "Enter" key.

![](https://raw.githubusercontent.com/wiki/Thinstation/thinstation/1.png)

This screen will timeout, so it's important to hit any key before it does. Press "Enter" key.
![](https://raw.githubusercontent.com/wiki/Thinstation/thinstation/2.png)

The first binary we want to enroll is `loader.efi`, so select it first.
![](https://raw.githubusercontent.com/wiki/Thinstation/thinstation/3.png)

After a visual verification that the hashes are the same between the one shown onscreen and the one you recovered from thinstation.us for the loader.efi binary, select `Yes`
![](https://raw.githubusercontent.com/wiki/Thinstation/thinstation/4.png)

Next, we need to select `Enroll Hash`, again
![](https://raw.githubusercontent.com/wiki/Thinstation/thinstation/5.png)

This time, we want to `enroll-vmlinuz`, select it to continue
![](https://raw.githubusercontent.com/wiki/Thinstation/thinstation/6.png)

After a visual verification that the hashes are the same between the one shown onscreen and the one you recovered from thinstation.us for the enroll-vmlinuz binary, select `Yes`
![](https://raw.githubusercontent.com/wiki/Thinstation/thinstation/7.png)

Finally, select `Exit`
![](https://raw.githubusercontent.com/wiki/Thinstation/thinstation/8.png)

If everything went as planned, you will see the following notification. The screen may or may not clear prior to printing this message, but should continue to boot.
![](https://raw.githubusercontent.com/wiki/Thinstation/thinstation/9.png)