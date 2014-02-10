Creating your own custom package is a lot simpler than it sounds, depending on what you want to do. Packages are simply tarballs in the Thinstation distro, which makes them pretty simple.

###A Simple Start
***

    cd <thinstation_root>/build/packages
    # copy the template package directory and files
    cp -r template <your_package_name>
    cd <your_package_name>

From there, simply place your files as needed. Executables belong in `bin/`, lib files belong in `lib/`.

####Initializing Your Package During Boot

You have the opportunity to initialize your package during the [Thinstation client's boot process](https://github.com/Thinstation/thinstation/wiki/startup-boot-behavior). Inside `/etc/init.d` you'll find a template designed with sections that run at specific times. Simply place your initialization commands in the appropriate section.

##### `etc/init.d/your_start_up_script` sections

**init)**

- Run during boot. You'll need to create a symlink to the init.d script in order to make it work.

        # commands start from your package root
        cd etc/[rc2.d|rc5.d]/
        ln -s /etc/init.d/<etc/init.d script_name>

- Any variable you use here may be defined in one of your thinstation.conf.\<something\> files.

**console)**

- contributions welcome!

**window)**

- contributions welcome!

**fullscreen)**

- contributions welcome!

**help)**

- contributions welcome!

__*)__

- contributions welcome!

####Add your package to the menu

Menu items belong in lib/menu. Change the name of the `example` file there to match your package name and edit appropriately.