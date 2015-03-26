This article is for crosstool-ng 1.17 on Archlinux. An article for Ubuntu 12.04 LTS is available: [[Cross Compile (Ubuntu 12.04) ]]

## Introduction

Compiling FREEDM on the TS-7800 takes a long time. We can do it faster by cross compiling! Building the enivronment takes a little while but the compile times are much better by a large factor, so It should be worth it.

I am assuming you are using the 2.6.34 kernel provided for the TS-7800. It is my understanding it is the only one you can get boost working on.

What you need:
* A copy of the source tarball for the kernel for the TS-7800. You can grab it from [this link](ftp://ftp.embeddedarm.com/ts-arm-sbc/ts-7800-linux/sources/linux-2.6.34-ts-src-nov-11-2011.tar.gz)
* A copy of crosstool-ng installed on your system. On Archlinux it is available from AUR so I assume it is available via Apt on debian and ubuntu. My version was 1.17.0. Other versions may not have the correct versions of the various libraries, YMMV.
* An internet connection on the machine you are building crosstool on
* g++, gcc, and subversion.

Cross compilation is supported beginning with FREEDM v1.3.

## Configuring Crosstool & Building Compilers

1. make a `ts7800` folder in your home directory. This will serve as the staging area for building the cross compiler. Collecting everything takes about 3.5GB, so keep that in mind. 
1. Put the `2.6.34.tar.gz` file (the source tarball for the TS-7800 kernel) in this folder.
1. Invoke `ct-ng menuconfig` from inside the ts7800 folder.
1. Go into the Paths and Misc options menu and select "Try features marked as EXPERIMENTAL"
1. Go back to the main menu and then into the Target Options menu. Confirm the following settings
    * Target architecture is arm
    * Endianness is Little Endian
    * the Bitness is 32-bit
    * Use EABI is selected
    * Set the architecture Level to be `armv5t`
    * Select the line that says "Floating Point (hardware)" and select to software.
1. Operating System Menu
    * Target OS should be set to linux.
    * Select the linux kernel version menu, then scroll to the bottom and choose "Custom Tarball or Directory" enter the path to the 2.6.34.tar.gz file (should be `/home/xxxx/ts7800/2.6.34.tar.gz`)
    * Select build shared libraries
    * Check installed headers.
1. Go into the binary utilities menu.
    * Select binutils version 2.22
1. Go into the C compiler menu
    * Select GCC version 4.5.3
    * Select C++ as an additional language
1. Go into the C-Libray menu
    * Select glibc version 2.13
1. Exit and save the configuration. Build to toolchain by invoking `ct-ng build` This part takes awhile.
1. Unless you changed the prefix from `${HOME}/x-tool/${CT_TARGET}` you should add `${HOME}/x-tools/arm-unknown-linux-gnueabi/bin/` to your PATH. You can do this for one session by doing `export PATH=$PATH:${HOME}/x-tools/arm-unknown-linux-gnueabi/bin/` adding this to `.bashrc` or similar will make it permanent.

## Building Boost

Because FREEDM does use some of the compiled boost headers, you'll need to cross-compile boost to be able to  build FREEDM. We recommend boost version 1.49, and these directions are for that version.

1. Download [Boost 1.49](http://www.boost.org/users/history/version_1_49_0.html) and extract it to your home directory, making a boost_1_49 directory. 
1. Go into the freshly extracted boost folder.
1. Invoke `./bootstrap.sh` in that folder, this will build boost jam for you.
1. Edit `tools/build/v2/user-config.jam` and add `using gcc : arm : arm-unknown-linux-gnueabi-g++ ;` to the top of the file.
1. Ensure the cross-compilers are on your path: `export PATH=$PATH:${HOME}/x-tools/arm-unknown-linux-gnueabi/bin/`
1. Invoke `b2` which will build Boost.

You will need to set BOOST_ROOT to point to this particular Boost folder whenever you compile. More details on that below.

## Building protocol buffers

Protocol buffers require the protocol buffers library to be installed on the target system. It is important to have the same version of protocol buffers on your build system as on the target system. On my system the protocol buffers version was 2.6.1

1. Verify the version of protocol buffers installed on your system using `protoc --version`
1. Download the source of the protocol buffers version you have installed and extract it.
1. Ensure the cross-compilers are on your path: `export PATH=$PATH:${HOME}/x-tools/arm-unknown-linux-gnueabi/bin/`
1. Inside the source folder invoke `./configure CC=arm-unknown-linux-gnueabi-gcc  CXX=arm-unknown-linux-gnueabi-g++ --host=arm-linux --with-protoc=protoc --prefix=${HOME}/x-tools/arm-unknown-linux-gnueabi/protobuf/`. `prefix` should be a folder where the resulting libraries can be placed after compilation.
1. Build the protocol buffers library with `make`.
1. Invoke `make install` to place the compiled libraries in the folder you specified with `prefix`
1. Copy the contents of the lib folder in your prefix directory to the TS7800 `${HOME}/x-tools/arm-unknown-linux-gnueabi/protobuf/lib` to your TS7800's `/usr/lib` folder. You should be copying several libprotobuf files.

Make note of the prefix directory you put the files in, you'll need it to compile FREEDM.

## Cross compiling FREEDM

Now that you have crosstool and boost built, you can compile FREEDM. You will need to feed some additional options to CMake so I recommend preparing a `crosscompile.sh` in your Broker directory. Here is mine:

    
    #!/bin/sh
    export PATH=$PATH:/home/scj7t4/x-tools/arm-unknown-linux-gnueabi/bin/
    export BOOST_ROOT=/home/scj7t4/programming/ts7800/boost_1_49_0
    CC=arm-unknown-linux-gnueabi-gcc CXX=arm-unknown-linux-gnueabi-g++ cmake -DPROTOBUF_LIBRARY=/home/scj7t4/x-tools/arm-unknown-linux-gnueabi/protobuf/lib/libprotobuf.so -DPROTOBUF_INCLUDE_DIR=/home/scj7t4/x-tools/arm-unknown-linux-gnueabi/protobuf/include/
    make -j4


You'll need to change the paths to match your environment, particularly, the location where you built boost, the path to where you placed the protocol buffers, and your home directory

This has the advantage of not muddling up your normal environment, since it only sets BOOST_ROOT for the purpose of compiling (environment variables are reset when the script exits) it is safe to use this method when you also need to compile boost natively on the same system.

Here is the procedure for cross compiling, step by step.

1. Ensure that your cross-compiling tool chain is on your path. This is done by setting the path variable.
1. Ensure that BOOST-ROOT points to the boost you built earlier. (This only works if the distribution's boost package is NOT installed)
1. Run CMake with specific compiler targets. The `CC=` and `CCX=` instruct cmake to use the gcc and g++ cross compilers you prepared earlier.
1. Invoke make.
1. Copy your new binary to the ARM board. You'll still need to have a config folder with the appropriate config files.

Enjoy! On my system, compiling FREEDM takes about 5 minutes vs. several hours to build it on the ARM board.