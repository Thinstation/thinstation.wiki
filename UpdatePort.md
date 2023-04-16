Sometimes an update for a port is needed.\
Here are the steps, with example gcc 12.2\
libstdc++so.6 will be updated also.

List GLIBC Versions in current environment: \
**strings /usr/lib/libstdc++.so.6 | grep GLIBC**

Probably the best is to start with a clear environment just from the beginning.

**git clone --depth 1 https://github.com/Thinstation/thinstation.git** \
A folder thinstation with the clone is created.
Start the  ** ./setup-chroot**, so the the base environment is build \

cd /ts/ports/core/gcc \

Edit the Pkgfile and change the gcc and islversion 
Both needs to fit together, also chck the download links \

_name=gcc_ \
_version=12.2.0_ \
__version=7_ \
__islver=0.24_ \
_release=1_ \
__commit=c2103c17_ \
_checkdepends=('dejagnu' 'inetutils')_ \
_options=('!emptydirs')_ \
_source=(ftp://gcc.gnu.org/pub/gcc/infrastructure/isl-${_islver}.tar.bz2 \_ \
        _ftp://gcc.gnu.org/pub/gcc/releases/gcc-$version/$name-$version.tar.xz_ \
        _)_ \

pkgmk is the needed tool, but you need to modify.

**vi /usr/bin/pkgmk** \
Comment the line \
export LC_ALL=POSIX to #export LC_ALL=POSIX \

#Create locale, otherwise bsdtar will fail 
**localedef -c -f UTF-8 -i en_US en_US.UTF-8** \
**export LC_ALL=en_US.UTF-8**

**pkgmk -i -d** \
#The download for the gcc and isl file should start. \
#But md5sum does not fit to the local stored \
#Reset md5. \
**pkgmk -um** \

#Start the build process, will take hours... \
**pkgmk -i -u** \
======> ERROR: Building '/ts/ports/core/gcc/gcc#12.2.0-1.pkg.tar.xz' failed. \
Reset the footprint \
**pkgmk -uf** \

Start again, now the package should install. \
**pkgmk -i -u** \


Add the end the new gcc is installed in the build environment, \
and a new port file is generated. This file and the pkgfile you can use \
for a new build environment to short up time for compiling and all the \
neccessary steps.











