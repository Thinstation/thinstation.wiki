After some time you will certainly want to update your clone of the Thinstation repository to include the latest  bugfixes. Before you start with this, you should save a copy of your `build.conf` and `thinstation.conf.*` files (or any other files you changed by intention) outside the repository. 

## Within the original branch
Let’s assume you want to stay within the Thinstation branch (i.e. line of development) you initially [[cloned|Getting-Started-with-Thinstation#cloning-the-thinstation-git-repository]].
Then enter these lines:
```
cd thinstation
./setup-chroot
clean_chroot
exit
git pull
```
This could take some time, depending on your internet connection and the activity of Thinstation development since your last update. After Git has finished you are free to reenter the chroot environment (`./setup-chroot`), restore your config files and continue development.

**Please note**: Copying config files around is not necessary if you created a new Git branch for your local changes (e.g. on config files). This is highly advisable, but outside the scope of this wiki. You can learn more about this topic from the [Git] homepage.