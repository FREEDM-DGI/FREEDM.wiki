This tutorial covers the installation and use of the [FREEDM DGI version 1.3.2](https://github.com/scj7t4/FREEDM/archive/1.3.2.tar.gz. You should acquire the DGI from this link or the [release](https://github.com/scj7t4/FREEDM/tree/release) branch on GitHub. If you choose to checkout the master branch from GitHub instead of the release branch, you should understand that the code you are pulling is experimental and unsupported.

The FREEDM codebase consists of two separate programs: the FREEDM DGI and the PSCAD Interface. A typical simulation environment will include multiple DGI, typically three or five, which may run on the same Linux machine or on different machines. The simulation itself runs on Windows, either in PSCAD, in which case the DGI will communicate with the PSCAD Interface on a Linux machine, or in RSCAD with an RTDS, in which case the DGI will communicate with FPGAs.

# System Requirements
This section lists system requirements for the FREEDM simulation.

## DGI and PSCAD Interface Requirements

The DGI and PSCAD Interface are tested on recent versions of popular GNU/Linux distributions and require components that can generally be installed from your package manager:

* ISO-compliant C++98 compiler (such as recent versions of GCC or Clang)
* CMake 2.6 or higher
* Boost 1.42 or higher, including binaries
  * _If you're running unstable development code rather than the stable FREEDM 1.3.x, you'll need at least Boost 1.47._
* Python 2.6.x or 2.7.x, but no higher
  * _If you're running unstable development code rather than the stable FREEDM 1.3.x, you'll need Python 2.7.x.
* NTP daemon (not required if only running the PSCAD interface)

### Boost

The recommended method to install Boost is through your system's package manager. If your distribution does not package a sufficiently recent version of Boost, refer to the [Boost documentation](http://www.boost.org/doc/) for instructions on compiling a newer version of Boost and installing it to `/usr/local/boost`. Some binary libraries are required; CMake will tell you which ones you are missing when you attempt to compile the DGI. Also remember to set the system path variable to include the Boost directory: `echo 'export BOOST_ROOT=/usr/local/boost/' >> ~/.bashrc`

### Python

FREEDM v1.3 uses Python 2.7 for the time being; newer versions will not work. You must have a binary in your path named `python2`; this is generally `/usr/bin/python2`. If you don't have this binary then `/usr/bin/python` is probably python2 and you can safely create a symlink: `ln -s /usr/bin/python /usr/bin/python2`. The DGI is not tested with Python 2.6.

### NTP

All DGI nodes must run an NTP daemon (such as chrony or ntpd) to synchronize their clocks. The DGI runs its own fine-grained clock synchronizer designed to correct _very small_ clock skews. However if two nodes' system clocks are off by a big amount, like one second or more, then there is no chance that the DGI's clock synchronizer will work and you will be unable to form groups.

### Hostnames

Each DGI must have a hostname and each node must be able to reach the host by that name. For directions [[Statically Configuring Hostnames For FREEDM]]

## PSCAD Simulation Requirements

- PSCAD v4.4 Educational Edition
- GFortran compiler
- sys/socket.h
- netdb.h

# DGI Installation
## Installation Outline
This section gives an outline of the steps required to install the DGI. It is meant to be used as a reference once the remainder of the tutorial has been understood:

    navigate to the base directory (FREEDM/Broker)
    cmake -DCMAKE_BUILD_TYPE=Release
    cp config/samples/* config/
    <Edit config files to your needs>
    make
    run the executable (./PosixBroker)

## Configuration Files

You will need to copy some sample configuration files from `Broker/config/samples/` into `Broker/config/` and then edit them to your needs.

The following files are mandatory:

* `Broker/config/freedm.cfg`
* `Broker/config/logger.cfg`
* `Broker/config/timings.cfg`

Alternate locations for all configuration files can be specified in freedm.cfg, and an alternate location for freedm.cfg can be specified when running DGI: `./PosixBroker --config config/alternate-freedm.cfg`

### freedm.cfg

`freedm.cfg` is the main configuration file for the DGI, containing a variety of settings with comments to explain each one. The most important settings here specify the hostnames and ports of the other DGI to attempt to form groups with, and the port to use for outgoing communications with other DGI. Be very careful to ensure that each hostname you specify here is resolvable on your network. We recommend simply using the same port for every DGI in the network; the sample configuration uses port 51870 for every DGI and you probably will not need to change this.

After setting up the DGI, you'll want to run `./PosixBroker -u` to print the ID of the current DGI and ensure it exactly matches an `add-host` directive of each peer DGI. For example:

```
[michael@victory-road Broker]$ ./PosixBroker -u
victory-road:51870
```

I want to form a group between this DGI and another DGI on a different machine. The other DGI's freedm.cfg must specify the following:

```
# Add some hosts to the peer list
add-host=victory-road:51870
```

### logger.cfg

`logger.cfg` is useful for overriding the global verbosity level of the simulation (specified in freedm.cfg) for specific source files. This is primarily useful for developers at Missouri S&T and so you can leave this file unaltered; we will probably make it optional in the future.

### timings.cfg

`timings.cfg` contains timings for the DGI; we recommend simply pointing to one of the provided timings samples in freedm.cfg; see [[Configuring Timings]] if you want to try generating timings specific to your system. *Each host in the simulation must use the same timings* which must be appropriate for the slowest DGI in the system, so if a system has two Core-2 computers and a TS-7800, all should use the TS-7800 timings.

### adapter.xml

Additionally, `Broker/config/adapter.xml` is required if RTDS devices are desired. (FREEDM will run without devices if this file is not specified in `freedm.cfg`.) Please see [[Writing the RTDS Adapter Specification]] for instructions on configuring this file. Note that the RTDS adapter can now communicate with the PSCAD interface.

## CMake and make

CMake is used to generate the project makefile. It's pretty simple to use. From the Broker folder:

```
cmake .
make
```

make will produce the PosixBroker executable in the Broker directory. (You will probably want to use make's -j flag to set the number of parallel jobs.) For this release there should not be any need to change any CMake options.

# Obtaining Support
If there is an issue with the installation or use of the FREEDM DGI software, please contact the DGI developers at freedm-dgi-grp at <spamfree> mst dot edu. The issue tracker should be used only if a software bug is suspected or a new feature required.