# FREEDM Configuration

This tutorial covers the installation and use of the FREEDM DGI.

## Download
**FIXME update this link; it should point to a git tag**
**[FREEDM DGI 1.3.0 Download](https://github.com/downloads/scj7t4/FREEDM/freedm-dgi-1.2.0.tar.gz)**

You should acquire the DGI from the above link and nowhere else. If you choose to checkout the repository from GitHub, be aware that the branch for the above release is [release](https://github.com/scj7t4/FREEDM/tree/release), not master. Although major changes are tested for regressions before they are pushed to the master branch, we emphasize that master is *unsupported and experimental*.

# System Overview
## FREEDM Architecture
**FIXME we need to rewrite this entire section**

The FREEDM Simulation Environment consists of at least three machines. Three Linux machines run an instance of the DGI Agent known as the FREEDM/Broker code. For PSCAD, One Windows machine runs an instance of the PSCAD Simulation and one additional Linux machine runs an instance of the Simulation Server known as the FREED/PSCAD-Interface code.

Note that in FREEDM 1.1, ./PosixBroker must be invoked from FREEDM/Broker rather than FREEDM/Broker/src. 

For RTDS based simulations, the DGI instead interacts with an FPGA using the RTDS driver, which is selected at compile time. 

The DGI Agents (Broker) communicate over an Ethernet connection that authenticates peers based on hostname. All Broker instances must use the same hostname list to prevent the system from entering a state where peers are unable to identify and communicate with each other.

The PSCAD Simulation (Simulation) communicates over an Ethernet connection to the Simulation Server (Interface). Signals from the Simulation are tabulated at the Interface where they reside until a query is received from a Broker instance. All communication between the Broker and the Simulation occurs at the Interface; there is no direct socket connection from Broker to Simulation.

## System Requirements
This section lists system requirements for the FREEDM simulation.

### DGI and PSCAD Interface Requirements

The DGI and PSCAD Interface are tested on recent versions of GNU/Linux and require components that can generally be installed from your package manager; however, for slower distributions (specifically Debian) you may need newer versions of these components than provided by your package manager. The version numbers provided are known-good versions, NOT minimum versions -- we recommend installing these components with your package manager and only upgrading to the specified versions if you experience problems.

- ISO-compliant C++98 compiler (e.g. GCC 4.7.1 or Clang 3.1)
- CMake 2.8
- Boost 1.50, including binaries
- Python 2.7 (required by the DGI but not the PSCAD Interface)

### Boost
The recommended method to install Boost is through your system's package manager. However, if you get Boost-related errors when compiling the DGI then you may require a newer version of Boost than provided by your distribution; for example, Boost 1.42, provided by Debian Squeeze, is known to be too old. In this case, refer to the [Boost documentation](http://www.boost.org/doc/) for instructions on compiling a newer version of Boost and installing it to `/usr/local/boost`. Some binary libraries are required; CMake will tell you which ones you are missing when you attempt to compile the DGI. Also remember to set the system path variable to include the Boost directory: `echo 'export BOOST_ROOT=/usr/local/boost/' >> ~/.bashrc`

### Python

FREEDM v1.3 uses Python 2. The python2 environment variable is required and must point to your python2 executable. This is set automatically on recent distributions, but for older systems like Debian Squeeze you will need to export it yourself: `echo 'export python2=/usr/bin/python' >> ~/.bashrc`

### PSCAD Simulation Requirements:

- PSCAD v4.4 Educational Edition
- GFortran compiler
- sys/socket.h
- netdb.h

# DGI Broker Installation
## Installation Outline
This section gives an outline of the steps required to install the DGI. It is meant to be used as a reference once the remainder of the tutorial has been understood:

    navigate to the base directory (FREEDM/Broker)
    cmake .
    cp config/samples/freedm.cfg config/
    cp config/samples/adapter.xml config/
    cp config/samples/logger.cfg config/
    <Edit config files to your needs>
    make
    run the executable (./PosixBroker)

** THIS PART NEEDS REWRITTEN **

## freedm.cfg
freedm.cfg is the main configuration file for the FREEDM software. Configuration of this file is the hardest part of the installation procedure. This section should be well understood. A sample configuration file is available in FREEDM/Broker/config/samples and should be copied to FREEDM/Broker/config and modified.

##Adding Peers
Each add-host direction is an identifier for one of the linux machines running the DGI software in the FREEDM Simulation Environment. The client-host and client-port line identifies the hostname and port number of the machine running the simulation Interface (either PSCAD or RTDS).

The content of each add-host entry should be the hostname of a linux machine. The hostname that should be used is the result of the linux 'hostname' command. Therefore, for each linux machine involved in the simulation environment, run the 'hostname' command and record the result. These results should be placed in the freedm.cfg file like so:

    add-host=hostname-result1:1870
    add-host=hostname-result2:1870
    add-host=hostname-result3:1870

The colon (:) is required and should have no extraneous characters before or after it. The number after the colon indicates the port number that will be used for that Interface / Broker instance. These port numbers can be changed, and they do not have to be identical.

The client-host and client-port directives define the interfaces which the RTDS and PSCAD drivers connect to. Typically the same hostname is specified in each freedm.cfg but the port number is different for each machine. For further information, please see our directions for configuring PSCAD and RTDS.

Editing freedm.cfg needs to be done on each machine. The add-host entries for a machine may contain itself without issue.

##Defining Devices
The add-device directive inserts a new device into a DGI's device pool. Devices can have a specified type that helps define their behavior in software. If the type is omitted, the device is assumed to be an SST:

    add-device=SST2 #This device is an SST named SST2
    add-device=BAT1:DRER #This device is a DRER named BAT1

The add-device directive should first specify be a globally unique identifier for a device. Optionally it may then have a colon and a type for that device.

## Debug Output
The verbose directive sets the global output level of the logger. We recommend a setting of 4 or 5 for this. Higher numbers can mean lots of output which can be overwhelming. In this version we offer a per-file logger for debugging purposes during development. The per file logger is configured in FREEDM/Broker/config/logger.cfg

## CMake and make

Before running cmake you should decide if you intend to use the RTDS or PSCAD driver.

Navigate to FREEDM/Broker and run the command `cmake . -DUSE_DEVICE_(RTDS|PSCAD)`. This will configure the Broker for compilation. Once CMake has finished, run the command `make` from the same directory, which will produce the PosixBroker executable in FREEDM/Broker/src. There are a large number of possible error messages that can be produced by CMake, which are covered in the remainder of this section. Errors are not expected to occur with make.

### Unable to find the requested Boost libraries.
    Unable to find the Boost header files.  Please set BOOST_ROOT to the root
    directory containing Boost or BOOST_INCLUDEDIR to the directory containing
    Boost's headers.

This error occurs when the system path directory is not set to include the Boost directory, and CMake cannot locate the required binaries and header files to continue. Either set the system path to include the Boost directory, or set BOOST_ROOT as indicated by the error message.

# Configuring Device Drivers

By this point you should have selected either PSCAD or RTDS for your device driving solution. Please continue from [[Run with RTDS]] or [[Setting Up PSCAD]] to continue.

# Obtaining Support
** This is wrong, issues are for real problems, not support requests. We should take support at freedm-dgi-grp@mst.edu but we need to "open" the group to allow posts from nonmembers (this does not mean nonmembers should be able to read the group).**

The FREEDM DGI authors are not required to respond to personal requests for help via e-mail. If there is an issue with the installation or use of the FREEDM DGI software, open an issue on the GitHub issue tracker to receive support. The issue tracker can be located [here](https://github.com/scj7t4/FREEDM/issues). Direct e-mail communication with a FREEDM-DGI author may not be acknowledged and is discouraged. Use the issue tracker for maximum support.