Tested on wincp(32bit) for shits and giggles

#1. get msys2
http://sourceforge.net/p/msys2/wiki/MSYS2%20installation/

#2. Install standard dependencies
1. open up the c:\msys2\mingw32_shell
1. copy paste this:

`pacman -S mingw-w64-i686-toolchain mingw-w64-i686-pkgconf mingw-w64-i686-cmake subversion make git`

which will install:
* mingw-w64-i686-toolchain
* mingw-w64-i686-pkgconf
* mingw-w64-i686-cmake
* subversion
* make
* git

#3. download, compile and install libsquish
from: https://code.google.com/p/libsquish/

    svn checkout http://libsquish.googlecode.com/svn/trunk/ libsquish
    mkdir libsquish/build
    cd libsquish/build
    cmake -G"MSYS Makefiles" \
    -DCMAKE_MAKE_PROGRAM:STRING=mingw32-make \
    -DCMAKE_SYSTEM_PREFIX_PATH:PATH=/mingw64/i686-w64-mingw32/ \
    -DCMAKE_INSTALL_PREFIX:PATH=/mingw32 \
    -DBUILD_SHARED_LIBS:BOOL=on \
    ../
    make install`

now for some reason the shared dll isnt copied to the install directories, i guess they expect that you will link it statically and i probably should but i'm still new at this so whatevs..

    # cp libquish.dll /mingw64/bin/
    # cd ~

#4. Download, compile and install OpenImageIO

1. get dependencies

    pacman -S mingw-w64-i686-boost
 
1. clone git respository

    
    mkdir -p ~/git/openimageio
    cd ~/git/openimageio
    git clone https://github.com/openimageio/oiio

 
download, configure and make MapConv

    # git clone https://github.com/enetheru/MapConv.git
    # mkdir MapConv/build
    # cd MapConv/build
    # cmake -G"MSYS Makefiles" \
    > -DCMAKE_SYSTEM_PREFIX_PATH:PATH=/mingw64/x86_64-w64-mingw32/ \
    > -DCMAKE_INSTALL_PREFIX:PATH=/mingw64
    > ../
    # make install