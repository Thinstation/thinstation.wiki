Create your own package
=======================

This is a very sketchy howto on creating your own package to get
included in your Thinstation build environment.

If you are including something that needs compiling (very likely),
please read the [Compiling your own package
howto](Developer:Compile "wikilink").

The easiest way to add your own package is to mimic how a similar
package works. There is also a sample package directory
packages/template.

The sample package structure looks like this

-   package/example/bin
-   package/example/etc
-   package/example/etc/cmd
-   package/example/etc/init.d
-   package/example/etc/rc5.d
-   package/example/lib
-   package/example/lib/menu
-   package/example/dependencies

package/example/dependencies
----------------------------

This file contains a list of all the other packages that need to be
included when you include your package

Add your own dependancies to this file, base should always be included.

`base`

package/example/bin
-------------------

Your own binaries should go here.

package/example/etc/cmd
-----------------------

In here you place the commands to start your application if using the
scripts

-   /etc/thinstation.packages or
-   /etc/thinstation.console

possible types are:

### example.global

This is the default if no others are supplied and is required

`CMD_GLOBAL="example"`

### example.fullscreen

`CMD_FULLSCREEN="example -FULLSCREEN"`

### example.menu

`<`*`please` `put` `an` `example` `here`*`>`

### example.console

`<`*`please` `put` `an` `example` `here`*`>  `

### example.window

`<`*`please` `put` `an` `example` `here`*`>`

package/example/etc/console
---------------------------

Place a 0 length file in here as the same name as the package if your
application is a Console App

`touch example`

package/example/etc/init.d
--------------------------

Your startup script should be in here and if required an initialisation
script (named example.init)

If you don't need to do any special initialisation for your application,
just create a symlink called example to /etc/thinstation.packages, e.g.

`ln -s /etc/thinstation.packages example`

For doing initialisation at startup you create your own init script
(called example.init)

`#! /bin/sh`\
`. /etc/thinstation.global`\
`# note you can replace this package with a symlink to /etc/thinstation.packages`\
`# for GUI apps, or /etc/thinstation.console for console apps`\
`# if you do then you will need to create a seperate initilization script for`\
`# any other parameters which need to be started at bootup`\
`case "$1" in`\
`   init)`\
`       if ! pkg_initialized $PACKAGE; then`\
`           # Your startup instructions go here`\
`           mkdir $HOME/.example`\
`           pkg_set_init_flag $PACKAGE`\
`       fi`\
`       ;;`\
`   console)`\
`       ;;`\
`   window)`\
`       ;;`\
`   fullscreen)`\
`       ;;`\
`   help)`\
`       echo "Usage: $0 init"`\
`       ;;`\
`   *)`\
`       exit 1`\
`       ;;`\
`   esac`\
`exit 0`

package/example/etc/rc5.d
-------------------------

Create a symlink to your initialisation script so that it is run at boot
time (S10example.init -\> ../init.d/example.init). e.g.

`ln -s ../init.d/example.init S10example.init`

package/example/lib
-------------------

Any additional libs go in here

package/example/lib/menu
------------------------

You can put a menu into blackbox and or icewm (and icons via xtdesk) by
placing a file in here with the same name as your package name.
(multiple lines for multiple entries allowed)

`package="example"; needs="x11"; title="Example application"; command="pkg window example"`\
`package="example"; needs="x11"; title="Example application[fs]"; command="pkg fullscreen example"`
