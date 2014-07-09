Thanks to the allegro ppl for giving me half this info when I was struggling
https://wiki.allegro.cc/index.php?title=Building_with_msys2

Step one, get msys2

http://sourceforge.net/p/msys2/wiki/MSYS2%20installation/

Step two download dependencies using pacman

    # pacman -S \
    > mingw-w64-x86_64-toolchain \
    > mingw-w64-x86_64-pkgconf \
    > mingw-w64-x86_64-cmake \
    > make \
    > git \
    > openimageio


FIXME Missing steps here include getting the nvtt sources, building and installing the shared libs. it fails for me when i try it and i havent managed to solve it yet, so stub out the code that depends on it in the CMakeLists.txt's and the header/source files etc. and the rest should compile but its as yet unsolved.

pull the git repo

    # git clone https://github.com/enetheru/MapConv.git

setup build dir

    # cd MapConv
    # mkdir build
    # cd build

Configure build

    # cmake \
    > -G"MSYS Makefiles" \
    > -DCMAKE_SYSTEM_PREFIX_PATH:PATH=/mingw64/x86_64-w64-mingw32/ \
    > ../

Compile

    # make