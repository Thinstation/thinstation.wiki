How does a thinstation get bootet..some thought..

1. kernel get loaded
2. kernel loads initrd and starts from it
3. busybox init process get started -- /etc/inittab
4. runlevel scripts get started -> rc2.d rc5.d package scripts 
5. autologin on console with TERM set to xinit
6. /etc/profile starts xinit for x gui
7. window manager comes up

