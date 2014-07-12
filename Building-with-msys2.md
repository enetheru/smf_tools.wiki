Thanks to the allegro ppl for giving me half this info when I was struggling
https://wiki.allegro.cc/index.php?title=Building_with_msys2

get msys2

http://sourceforge.net/p/msys2/wiki/MSYS2%20installation/

open up the MinGW-w64 Win64 shell

Download dependencies using pacman

    # pacman -S \
    > mingw-w64-x86_64-openimageio \
    > mingw-w64-x86_64-toolchain \
    > mingw-w64-x86_64-pkgconf \
    > mingw-w64-x86_64-cmake \
    > subversion \
    > make \
    > git

download, compile and install libsquish from https://code.google.com/p/libsquish/

    # svn checkout http://libsquish.googlecode.com/svn/trunk/ libsquish
    # mkdir libsquish/build
    # cd libsquish/build
    # cmake -G"MSYS Makefiles" \
    > -DCMAKE_SYSTEM_PREFIX_PATH:PATH=/mingw64/x86_64-w64-mingw32/ \
    > -DCMAKE_INSTALL_PREFIX:PATH=/mingw64 \
    > -DBUILD_SHARED_LIBS:BOOL=on \
    > ../
    # make install

now for some reason the shared dll isnt copied to the install directories, i guess they expect that you will link it statically and i probably should but i'm still new at this so whatevs..

    # cp libquish.dll /mingw64/bin/
    # cd ~

download, configure and make MapConv

    # git clone https://github.com/enetheru/MapConv.git
    # mkdir MapConv/build
    # cd MapConv/build
    # cmake -G"MSYS Makefiles" \
    > -DCMAKE_SYSTEM_PREFIX_PATH:PATH=/mingw64/x86_64-w64-mingw32/ \
    > -DCMAKE_INSTALL_PREFIX:PATH=/mingw64
    > ../
    # make install