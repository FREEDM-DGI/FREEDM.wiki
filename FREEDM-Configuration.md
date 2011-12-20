This tutorial covers the installation and use of the FREEDM-DGI. It contains the following sections:

- **System Overview** : FREEDM-DGI architecture, system requirements, and an installation outline.
- **DGI Broker Installation** : configuration and compilation of a single DGI agent.
- **PSCAD Interface Installation** : configuration and compilation of the interface between DGI and PSCAD.
- **PSCAD Simulation Configuration** : configuration of PSCAD to allow interaction with the simulation interface.
- **Running a PSCAD Simulation** : startup order and expected simulation results.
- **Obtaining Support** : contact information for installation questions.

# System Overview
## FREEDM Architecture
The FREEDM Simulation Enviroment consists of five machines. Three linux machines run an instance of the DGI Agent known as the FREEDM/Broker code. One windows machine runs an instance of the PSCAD Simulation. One additional linux machine runs an instance of the Simulation Server known as the FREED/PSCAD-Interface code. This architecture is represented in the following diagram:

The DGI Agents (Broker) communicate over an Ethernet connection that authenticates peers based on hostname. All Broker instances must use the same hostname list to prevent the system from entering a state where peers are unable to identify and communicate with each other.

The PSCAD Simulation (Simulation) communicates over an Ethernet connection to the Simulation Server (Interface). Signals from the Simulation are tabulated at the Interface where they reside until a query is received from a Broker instance. All communication between the Broker and the Simulation occurs at the Interface; there is no direct socket connection from Broker to Simulation.

At a minimum four machines, real or virtual, must be available to run the FREEDM-DGI. Each Broker instance must have its own machine; multiple instances of the DGI Agent on a single machine will be unable to communicate with each other. The Interface can reside either on one of the Broker machines or on its own machine, but use of a shared machine is unsupported. The Simulation must reside on a separate windows machine.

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

    navigate to the base directory (FREEDM/Broker or FREEDM/PSCAD-Interface)
    edit hostname.cfg
    cmake CMakeLists.txt
    make
    navigate to the src directory (FREEDM/Broker/src or FREEDM/PSCAD-Interface/src)
    run the executable (FREEDM/Broker/src/PosixBroker or FREEDM/PSCAD-Interface/src/driver)

# DGI Broker Installation
## Boost 1.46
The recommended method to install Boost is through the package manager. Install the package for libboost-all-dev of version 1.46 or newer. If a package is unavailable, refer to the [Boost documentation](http://www.boost.org/doc/libs/1_47_0/more/getting_started/unix-variants.html) on the manual installation procedure. [Section 1](http://www.boost.org/doc/libs/1_47_0/more/getting_started/unix-variants.html#get-boost) and [Section 5](http://www.boost.org/doc/libs/1_47_0/more/getting_started/unix-variants.html#prepare-to-use-a-boost-library-binary) are both relevant. For the manual installation, remember to prepare binaries for the system requirements stated earlier in this tutorial and to set the system path variable to point to the root Boost directory.

## hostname.cfg

## cmake and make

## later modifications

# PSCAD Interface Installation
The Interface code has been designed to mirror the Broker code. Therefore, the installation procedure for the two components is identical. First obtain the required boost libraries and header files. Navigate to the Interface base directory at FREEDM/PSCAD-Interface. All commands should be executed from this base directory. Replace hostname.cfg with a version suited to the intended simulation environment. Run cmake on CMakeLists.txt. Run make. Refer to the section on Broker Installation for more detailed instructions and possible cmake errors.

# PSCAD Simulation Configuration

# Running a PSCAD Simulation

# Obtaining Support

ERRORS:
1) hostname.cfg errors
CMake Error at CMakeLists.txt:39 (message):
  Failed to generate freedm.cfg
...entries are not in there
...entry for current hostname is not there
......must match terminal 'hostname' output in DGI-N= field
  Get full list from configure.pl source code
2) boost libraries are not installed
  Unable to find the requested Boost libraries.

  Unable to find the Boost header files.  Please set BOOST_ROOT to the root
  directory containing Boost or BOOST_INCLUDEDIR to the directory containing
  Boost's headers.
3) Error(2):	Exception in main():Permission denied
  invalid port number (1-2000 range)

ROUTES:
-install boost package (libboost-all-dev) 1.44.0 or newer
-download boost source
--configure it
--bjam it
--set lib path

Message
psocket.c:7:19: error: netdb.h: No such file or directory
Message
psocket.c:8:24: error: sys/socket.h: No such file or directory