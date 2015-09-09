## Choosing a build environment
First of all you have to set up a **[Thinstation](https://github.com/Thinstation/thinstation/wiki) build environment** for boot images. You can choose between either
* a pre-configured, dedicated Linux installation called **[[“DevStation”|DevStation setup]]** and
* a **standard Linux installation** of your choice that meets a few requirements (e.g. git). Read on.


## Cloning the Thinstation Git repository
Let’s assume you choose the second option from above. Then you need a reasonably modern Linux installation with [Git](http://git-scm.com/) installed.

Start up a shell window and run:

    git clone --depth 1 git://github.com/Thinstation/thinstation.git -b 5.4-Stable

This will clone the current stable Thinstation branch into a newly created directory `thinstation`.

*More to follow soon…*