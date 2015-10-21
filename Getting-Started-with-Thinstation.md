## Choosing a build environment
First of all you have to set up a **[Thinstation](http://thinstation.github.io/thinstation/) build environment** for boot images. You can choose between either
* a pre-configured, dedicated Linux installation called **[[“DevStation”|DevStation setup]]** and
* a **standard Linux installation** of your choice that meets a few requirements (e.g. [Git]). See below for further instructions.


## Cloning the Thinstation Git repository
Let’s assume you chose the second option from above. Then you need a reasonably modern Linux installation with [Git][] installed.
[Git]: http://git-scm.com/

Start up a shell window and run:

    git clone --depth 1 git://github.com/Thinstation/thinstation.git -b 5.4-Stable

This will clone the current stable Thinstation branch into a newly created directory `thinstation`.

## Building a boot image
Enter the [chroot](https://en.wikipedia.org/wiki/Chroot) building environment:
```
cd thinstation
./setup-chroot
```
This will take a few seconds. You will end up reading the file [`README.md`](https://github.com/Thinstation/thinstation/blob/5.4-Stable/README.md). Leave the pager application by pressing `q`. 

Let’s move on with building your first Thinstation boot image:
```
cd build
./build
```
This will again take some time (up to a few minutes, depending on your system). In the subdirectory `boot-images` three flavours of boot images get created. You could now go and [[boot|Deployment]] either of these images, but they probably will be of no real use to you, because the standard configuration will not suite your needs.

If necessary you can use the `--kernel` option of the `build` script to choose a certain Linux kernel. Apart from `SMP` (the default) for a [SMP](https://en.wikipedia.org/wiki/Symmetric_multiprocessor_system) kernel you can choose from `UP` for a uniprocessor kernel or `64` for a 64 bit only kernel. Example: `./build --kernel UP` 

## What’s next?
### Configuration
After having seen how to build Thinstation boot images, it is time for you to adapt the configuration to your requirements. This involves
* deciding how to **[[deploy|Deployment]]** Thinstation (how to boot up your thin clients),
* analysing the **target hardware** (where your boot image is intended to be run on),
* choosing the **applications** (or protocols) to be used by the end user and
* for each application defining the **parameters** (details on how it should operate). See [[here|Configuration]] for further instructions.

### Updating the repository
After some time you will certainly want to update your clone of the Thinstation repository. Before you start with this, you should save a copy of your `build.conf` and `thinstation.conf.*` files outside the repository. Then enter these lines:
```
cd thinstation
./setup-chroot
clean_chroot
exit
git pull
```
This could take some time, depending on your internet connection and the activity of Thinstation development since your last update. After Git has finished you are free to reenter the chroot environment (`./setup-chroot`), restore your config files and continue development.

**Please note**: Copying config files around is not necessary if you created a new Git branch for your local changes (e.g. on config files). This is highly advisable, but outside the scope of this wiki. You can learn more about this topic from the [Git] homepage.