get msys2

http://sourceforge.net/p/msys2/wiki/MSYS2%20installation/

open up the MinGW-w64 Win64 shell

Download dependencies using pacman

    pacman -S mingw-w64-x86_64-{openimageio,toolchain,pkgconf,cmake} make git

download, configure and make smf_tools

    git clone --depth 1 https://github.com/enetheru/smf_tools.git
    mkdir smf_tools/build
    cd smf_tools/build
    cmake -G"MSYS Makefiles" -DCMAKE_SYSTEM_PREFIX_PATH:PATH=/mingw64/x86_64-w64-mingw32/ -DCMAKE_INSTALL_PREFIX:PATH=/mingw64 -DCMAKE_BUILD_TYPE:STRING=Release ../
    make install