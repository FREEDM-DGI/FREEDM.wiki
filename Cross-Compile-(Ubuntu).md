# WORK IN PROGRESS, DO NOT READ.

Ubuntu 12.04 LTS

- Install packages
- Build Crosstool
- Download Boost 1.49
- Build Boost
- Get FREEDM source
- Build FREEDM
- Transfer to target.

## Install Required Packages

```
sudo apt-get install flex bison automake libtool ncurses-dev texinfo lzma
sudo apt-get install gawk cvs patch g++ gpref subversion
```

## Installing Crosstool-ng

Extract the downloaded package

```
tar xjvf crosstool-ng-1.19.0.tar.bz2
```

Then, make crosstool.

```
cd crosstool-ng-1.19.0
./configure
make
sudo make install
```

This only took like 30 seconds.