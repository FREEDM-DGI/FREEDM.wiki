# FREEDM Configuration
## Before You Begin

Note that we've changed some of the organization of the project since the last release! Please re-read the document carefully to avoid any problems. We recommend you setup FREEDM 1.1.0 in a directory independent of the 1.0 release.

This release includes an experimental driver for RTDS that no longer requires the CLineServer. However, if you run into issues, The PSCAD-Interface code remains unchanged since the last release and any interfacing solutions involving modifications to the PSCAD-Interface should still work (Your mileage may vary).

### Notice!

We've discovered an issue where Ubuntu machines are not able to compile FREEDM. If during compilation you get the error:

    Linking CXX executable PosixBroker
    /usr/bin/ld: src/libbroker.a(GroupManagement.cpp.o): undefined reference to symbol   'pthread_mutexattr_settype@@GLIBC_2.2.5'
    /usr/bin/ld: note: 'pthread_mutexattr_settype@@GLIBC_2.2.5' is defined in DSO /lib/x86_64-linux-gnu/libpthread.so.0 so try adding it to the linker command line
    /lib/x86_64-linux-gnu/libpthread.so.0: could not read symbols: Invalid operation
    collect2: ld returned 1 exit status
    make[2]: *** [PosixBroker] Error 1
    make[1]: *** [CMakeFiles/PosixBroker.dir/all] Error 2
    make: *** [all] Error 2

Open the file CMakeList.txt, locate the line `set(COMMON_FLAGS "-g -lpthread")` and set it to `set(COMMON_FLAGS "-g")`

### What is new in this release
* Stability Improvements for State Collection And Load Balancing
* Prototype Real-Time Round Robin Scheduling Service (See [[Keeping It Real-Time]] and [[Timer Settings in the Real time code]] for information on the scheduler and how to adjust the RT parameters)
* Experimental RTDS Interface Code
* More/Better device types and configuration options
* Enhanced debugging!

## Introduction
This tutorial covers the installation and use of the FREEDM-DGI. It contains the following sections:

- **System Overview** : FREEDM-DGI architecture, system requirements, and an installation outline.
- **DGI Broker Installation** : configuration and compilation of a single DGI agent.
- **PSCAD Interface Installation** : configuration and compilation of the interface between DGI and PSCAD.
- **PSCAD Simulation Configuration** : configuration of PSCAD to allow interaction with the simulation interface.
- **Running a PSCAD Simulation** : startup order and expected simulation results.
- **Obtaining Support** : contact information for installation questions.

This section has been updated on January 18th. The content of the ZIP is unchanged but the links may be different.

This tutorial assumes the FREEDM-DGI has already been downloaded. Obtain the code [here](https://github.com/scj7t4/FREEDM/zipball/1.1.0). Note that the **master branch is unsupported**. You should acquire FREEDM-DGI from the above link and nowhere else. If you choose to checkout the repository from github, be aware that the branch for FREEDM-DGI v1.1 is [release](https://github.com/scj7t4/FREEDM/tree/release) not master.

# System Overview
## FREEDM Architecture
The FREEDM Simulation Environment consists of at least 3 machines. Three linux machines run an instance of the DGI Agent known as the FREEDM/Broker code. For PSCAD, One windows machine runs an instance of the PSCAD Simulation and one additional linux machine runs an instance of the Simulation Server known as the FREED/PSCAD-Interface code. This architecture is represented in the following diagram:

![Simulation Environment](http://i.imgur.com/a4eiS.png)

For RTDS based simulations, the DGI instead interact with a FPGA using the RTDS driver, which is selected at compile time. 

The DGI Agents (Broker) communicate over an Ethernet connection that authenticates peers based on hostname. All Broker instances must use the same hostname list to prevent the system from entering a state where peers are unable to identify and communicate with each other.

The PSCAD Simulation (Simulation) communicates over an Ethernet connection to the Simulation Server (Interface). Signals from the Simulation are tabulated at the Interface where they reside until a query is received from a Broker instance. All communication between the Broker and the Simulation occurs at the Interface; there is no direct socket connection from Broker to Simulation.

## System Requirements
This section lists system requirements for the FREEDM-DGI. Because the FREEDM-DGI is a distributed system, not all requirements must be met on a single machine. Universal Requirements must be met on each machine, Broker Requirements must be met on machines that use the FREEDM/Broker branch of code, Interface Requirements must be met on machines that use the FREEDM/PSCAD-Interface branch of code, Simulation Requirements must be met on machines that run the PSCAD Simulation, and Fabric Requirements refer to an optional unsupported branch of code that manages the distributed systems through a single terminal. This tutorial will not cover the use of Fabric, which is discussed in more detail [here](https://github.com/scj7t4/FREEDM/wiki/Using-fabric).

### Universal Requirements:

- GCC C++ Compiler
- CMake 2.6
- Perl

### Broker Requirements:

- Boost 1.46 with binaries:
  - Boost.System
  - Boost.Thread
  - Boost.Serialization
  - Boost.ProgramOptions

### Interface Requirements:

- Boost 1.46 with binaries:
  - Boost.System
  - Boost.Thread
  - Boost.ProgramOptions

### Simulation Requirements:

- PSCAD V4.4 Educational Edition
- GFortran Compiler
- sys/socket.h
- netdb.h

### Fabric Requirements:

- Fabric 1.3.1
- Python 2.7
- SSH access

## Installation Outline
This section gives an outline of the steps required to install a FREEDM-DGI component. It is meant to be used as a reference once the remainder of the tutorial has been understood:

**Changed from 1.0: The PosixBroker binary is now created in FREEDM/Broker and the generated config files are placed in FREEDM/Broker/config**

    navigate to the base directory (FREEDM/Broker)
    cmake CMakeLists.txt -DUSE_DEVICE_(PSCAD|RTDS)=On
    cp config/samples/freedm.cfg config/
    cp config/samples/FPGA.xml config/
    cp config/samples/logger.cfg config/
    <Edit config files to your needs>
    make
    navigate to where the binary was created (FREEDM/Broker)
    run the executable (FREEDM/Broker/PosixBroker)

# DGI Broker Installation
## Boost 1.46
The recommended method to install Boost is through your system's package manager. In Ubuntu, install the package for libboost-all-dev of version 1.46.1 or newer. If a package is unavailable, refer to the [Boost documentation](http://www.boost.org/doc/libs/1_46_1/more/getting_started/unix-variants.html) on the manual installation procedure. [Section 1](http://www.boost.org/doc/libs/1_46_1/more/getting_started/unix-variants.html#get-boost) and [Section 5](http://www.boost.org/doc/libs/1_46_1/more/getting_started/unix-variants.html#prepare-to-use-a-boost-library-binary) are both relevant. For manual installations, remember to prepare binaries for the system requirements stated earlier, and remember to set the system path variable to include the Boost directory by adding `export BOOST_ROOT=/usr/local/boost/` to ~/.bashrc (assuming Boost is installed to that location).

## freedm.cfg
freedm.cfg is the main configuration file for the FREEDM software. Configuration of this file is the hardest part of the installation procedure. This section should be well understood. A sample configuration file is available in FREEDM/Broker/config/samples and should be copied to FREEDM/Broker/config and modified.

##Adding Peers
Each add-host direction is an identifier for one of the linux machines running the DGI software in the FREEDM Simulation Environment. The client-host and client-port line identifies the hostname and port number of the machine running the simulation Interface (either PSCAD or RTDS).

The content of each add-host entry should be the hostname of a linux machine. The hostname that should be used is the result of the linux 'hostname' command. Therefore, for each linux machine involved in the simulation environment, run the 'hostname' command and record the result. These results should be placed in the freedm.cfg file like so:

    add-host=hostname-result1:1870
    add-host=hostname-result2:1870
    add-host=hostname-result3:1870

The colon (:) is required and should have no extraneous characters before or after it. The number after the colon indicates the port number that will be used for that Interface / Broker instance. These port numbers can be changed, and they do not have to be identical.

The client-host and client-port directives define the interfaces which the RTDS and PSCAD drivers connect to. Typically the same hostname is specified in each freedm.cfg but the port number is different for each machine. For further information, please see our directions for configuring PSCAD and RTDS. (LINK!)

Editing freedm.cfg needs to be done on each machine. The add-host entries for a machine may contain itself without issue.

##Defining Devices
The add-device directive inserts a new device into a DGI's device pool. Devices can have a specified type that helps define their behavior in software. If the type is omitted, the device is assumed to be an SST:

    add-device=SST2 #This device is an SST
    add-device=BAT1:DRER #This device is a DRER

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

This error occurs when the system path directory is not set to include the Boost directory, and cmake cannot locate the required binaries and header files to continue. Either set the system path to include the Boost directory, or set BOOST_ROOT as indicated by the error message.

### Failed to open _
This error indicates that either a file could not be read or wrote. It occurs most often when the user has insufficient privilege to either read or write to the FREEDM subdirectories. Try to run cmake with elevated privileges.

### WARNING: Invalid Hostname
A hostname entry in hostname.cfg is invalid. Valid hostnames consist of the following set of characters: a-z, A-Z, 0-9, period (.), hyphen (-). A valid hostname should be 1-63 characters long and should not begin or end with a hyphen (-). Check that all entries in hostname.cfg have a valid hostname.

### WARNING: Invalid Port Number
A port entry in hostname.cfg is invalid. This means the port number is either non-numeric, 0, or >65535. Check that all entries in hostname.cfg are ended with a colon followed by a number in the range of [1,65535].

### ERROR: _ corrupt in file hostname.cfg
The hostname, the port number, or both has been omitted from a hostname.cfg entry. Make sure the format of the file is _=hostname:port where _ refers to the variable string produced by this error message.

### ERROR: Duplicate hostname _ in hostname.cfg
The hostname _ has been used for two DGI-# entries in hostname.cfg. It is impossible for two Broker instances to use the same hostname, so remove the duplicate hostnames from the file.

### ERROR: This hostname _ not in configuration file
This error occurs if you run cmake in FREEDM/Broker and the hostname of the current machine is not found in hostname.cfg. It is impossible to compile the FREEDM-DGI code on a machine not in hostname.cfg since the compilation procedure produces a series of configuration files that depend on the current machine's index in the hostname.cfg file. Either add the hostname of the current machine to hostname.cfg under one of the DGI-# entries, or use cmake only on those machines that are included in the file.

### ERROR: This hostname _ does not match PSCAD
This error occurs if you run cmake in FREEDM/PSCAD-Interface and the entry for PSCAD in hostname.cfg does not match the hostname of the machine running cmake. Change the PSCAD entry to reflect the hostname of the current machine, or run cmake on the machine with a hostname that corresponds to the PSCAD= entry.

## later modifications
If the hostname.cfg has to be changed to reflect a change in the simulation environment, rerun `cmake CMakeLists.txt` from the base directory. It is not necessary to rerun `make`. This should be done on each of the linux machines, including the Interface.

If more extensive modifications are required, beyond the automatic configuration generation of cmake, manual modification of the files FREEDM/Broker/src/freedm.cfg FREEDM/PSCAD-Interface/src/simserv.cfg and FREEDM/PSCAD-Interface/src/simserv.xml is possible but unsupported. Some details on such modification are included in a separate [guide](https://github.com/scj7t4/FREEDM/wiki/Configuring-freedm). Note that cmake will always override these files, so custom modifications will be lost the next time cmake is invoked.

# Configuring Device Drivers

By this point you should have selected either PSCAD or RTDS for your device driving solution. Please continue from [[Setting Up RTDS]] or [[Setting Up PSCAD]] to continue.

# Obtaining Support
The FREEDM-DGI authors are not required to respond to personal requests for help via e-mail. If there is an issue with the installation or use of the FREEDM-DGI software, open an issue on the github issue tracker to receive support. The issue tracker can be located [here](https://github.com/scj7t4/FREEDM/issues). Direct e-mail communication with a FREEDM-DGI author may not be acknowledged and is discouraged. Use the issue tracker for maximum support.