After some time you will certainly want to update your clone of the Thinstation repository to include the latest  bugfixes. Before you start with this, you should save a copy of your `build.conf` and `thinstation.conf.*` files (or any other files you changed by intention) outside the repository. 

## Staying within the original branch
Let’s assume you want to stay within the [Thinstation branch][tsbranches] (i.e. line of development) you initially [[cloned|Getting-Started-with-Thinstation#cloning-the-thinstation-git-repository]].
[tsbranches]: https://github.com/Thinstation/thinstation/branches
Then enter these lines:

    cd thinstation
    ./setup-chroot
    clean_chroot
    exit
    git pull

This could take some time, depending on your internet connection and the activity of Thinstation development since your last update. After Git has finished you are free to reenter the chroot environment (`./setup-chroot`), restore your config files and continue development.

**Please note**: Copying config files around is not necessary if you created a new Git branch for your local changes (e.g. on config files). This is highly advisable, but outside the scope of this wiki. You can learn more about this topic from the [Git] homepage.
[Git]: https://git-scm.com/

## Changing to a newer branch
From time to time, a new [Thinstation branch][tsbranches] (e.g. `5.5-Stable`) emerges. If you want to jump to a  branch that was not a part of your [[original clone|Getting-Started-with-Thinstation#cloning-the-thinstation-git-repository]], you can use the following commands to do so.

    git fetch origin <Branch Name>:<Branch Name>
    git branch --set-upstream-to=origin/<Branch Name> <Branch Name>
    git checkout <Branch Name>

For example

    git fetch origin 5.5-Stable:5.5-Stable
    git branch --set-upstream-to=origin/5.5-Stable 5.5-Stable
    git checkout 5.5-Stable

You might also need to make sure your working area is compatible with a “factory reset”. Make sure all your changes are backed-up, then nuke your checkout like this.  

    cd /thinstation
    rm -rf *
    git checkout -f