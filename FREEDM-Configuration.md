# Before You Begin

Note that we've changed some of the organization of the project since the last release! Please re-read the document carefully to avoid any problems. We recommend you setup FREEDM 1.1.0 in a directory independent of the 1.0 release.

This tutorial covers the installation and use of the FREEDM-DGI. It contains the following sections:

- **System Overview** : FREEDM-DGI architecture, system requirements, and an installation outline.
- **DGI Broker Installation** : configuration and compilation of a single DGI agent.
- **PSCAD Interface Installation** : configuration and compilation of the interface between DGI and PSCAD.
- **PSCAD Simulation Configuration** : configuration of PSCAD to allow interaction with the simulation interface.
- **Running a PSCAD Simulation** : startup order and expected simulation results.
- **Obtaining Support** : contact information for installation questions.

This section has been updated on January 18th. The content of the ZIP is unchanged but the links may be different.

This tutorial assumes the FREEDM-DGI has already been downloaded. Obtain the code [here](https://github.com/scj7t4/FREEDM/zipball/v1.1.0). Note that the **master branch is unsupported**. You should acquire FREEDM-DGI from the above link and nowhere else. If you choose to checkout the repository from github, be aware that the branch for FREEDM-DGI v1.1 is [release](https://github.com/scj7t4/FREEDM/tree/release) not master.

# System Overview
## FREEDM Architecture (RTDS)
The FREEDM Simulation Environment consists of 3 Machines, an FPGA and an RTDS.  Three linux machines each run an instance of the DGI Agent known as the FREEDM/Broker code. In this release we have bundled our RTDS driver which eliminates the need for a "Simulation Server" for the RTDS deployment and instead interacts directly with the FPGA.

The DGI Agents (Broker) communicate over an Ethernet connection that authenticates peers based on hostname. All Broker instances must use the same hostname list to prevent the system from entering a state where peers are unable to identify and communicate with each other.

All agents communicate via Ethernet with an FPGA board which is responsible for multiplexing their responses into the FREEDM software. As with our PSCAD code, the Broker avoids directly communicating with the FPGA by the use of RTDS drivers which handle the communication channel.

At a minimum three machines (and an FPGA), real or virtual, must be available to run the FREEDM-DGI. Each Broker instance must have its own machine; multiple instances of the DGI Agent on a single machine will be unable to communicate with each other. The Interface can reside either on one of the Broker machines or on its own machine, but use of a shared machine is unsupported.

## FREEDM Architecture (PSCAD)
The FREEDM Simulation Environment consists of five machines. Three linux machines run an instance of the DGI Agent known as the FREEDM/Broker code. One windows machine runs an instance of the PSCAD Simulation. One additional linux machine runs an instance of the Simulation Server known as the FREED/PSCAD-Interface code. This architecture is represented in the following diagram:

![Simulation Environment (PSCAD)](http://i.imgur.com/a4eiS.png)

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

### Simulation Requirements (PSCAD):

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
    navigate to the binary (FREEDM/Broker or FREEDM/PSCAD-Interface/src (:wPSCAD))
    run the executable (FREEDM/Broker/PosixBroker or FREEDM/PSCAD-Interface/src/driver (PSCAD))

# DGI Broker Installation
## Boost 1.46
The recommended method to install Boost is through your system's package manager. In Ubuntu, install the package for libboost-all-dev of version 1.46.1 or newer. If a package is unavailable, refer to the [Boost documentation](http://www.boost.org/doc/libs/1_46_1/more/getting_started/unix-variants.html) on the manual installation procedure. [Section 1](http://www.boost.org/doc/libs/1_46_1/more/getting_started/unix-variants.html#get-boost) and [Section 5](http://www.boost.org/doc/libs/1_46_1/more/getting_started/unix-variants.html#prepare-to-use-a-boost-library-binary) are both relevant. For manual installations, remember to prepare binaries for the system requirements stated earlier, and remember to set the system path variable to include the Boost directory by adding `export BOOST_ROOT=/usr/local/boost/` to ~/.bashrc (assuming Boost is installed to that location).

## hostname.cfg
hostname.cfg is a simple file of the following format:

    PSCAD=
    DGI-1=
    DGI-2=
    DGI-3=

Configuration of this file is the hardest part of the installation procedure. This section should be well understood.

Each line of hostname.cfg is an identifier for one of the linux machines in the FREEDM Simulation Environment. The PSCAD line identifies the hostname and port number of the machine running the simulation Interface. Each DGI-# line identifies a single instance of the Broker. A line should never be omitted, and a new entry should never be added, without contacting Missouri S&T for further support.

The content of each entry should be the hostname of a linux machine. The hostname that should be used is the result of the linux 'hostname' command. Therefore, for each linux machine involved in the simulation environment, run the 'hostname' command and record the result. Add the hostnames to the file as follows:

    PSCAD=hostname-result0:4000
    DGI-1=hostname-result1:1870
    DGI-2=hostname-result2:1870
    DGI-3=hostname-result3:1870

The colon (:) is required and should have no extraneous characters before or after it. The number after the colon indicates the port number that will be used for that Interface / Broker instance. These port numbers can be changed, and they do not have to be identical. The Broker hostnames can be inserted after any of the DGI-# identifiers, the order does not matter. The Interface hostname **must** be inserted after the PSCAD identifier.

Note that the PSCAD port number is misleading: the Interface will use N+1 port numbers, where N is the number of Broker instances, starting with the number entered into this file. For this example, the Interface machine will use ports 4000, 4001, 4002, and 4003. The first port number is dedicated to the PSCAD Simulation, and additional ports are used for each Broker instance. This is mentioned in case of unexpected port conflicts.

Once hostname.cfg has been modified, it should be copied to each of the linux machines. For Broker machines, it should be placed in FREEDM/Broker. For the Interface machine, it should be placed in FREEDM/PSCAD-Interface. Note that an empty version of hostname.cfg is already in these directories to indicate the format of the file and where the file should be placed. It is not recommended that multiple hostname.cfg files be typed by hand, as errors in this file would be bad.

## CMake and make
Navigate to FREEDM/Broker and run the command `cmake CMakeLists.txt`. This will configure the Broker for compilation. Once CMake has finished, run the command `make` from the same directory, which will produce the PosixBroker executable in FREEDM/Broker/src. There are a large number of possible error messages that can be produced by CMake, which are covered in the remainder of this section. Errors are not expected to occur with make.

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

# PSCAD Interface Installation
The Interface code has been designed to mirror the Broker code. Therefore, the installation procedure for the two components is identical. First obtain the required boost libraries and header files. Navigate to the Interface base directory at FREEDM/PSCAD-Interface. All commands should be executed from this base directory. Replace hostname.cfg with a version suited to the intended simulation environment. Run cmake on CMakeLists.txt. Run make. Refer to the section on Broker Installation for more detailed instructions and possible cmake errors.

# PSCAD Simulation Configuration
Configuration of the PSCAD Simulation is the second hardest part of the installation procedure. The integration of PSCAD with TCP Sockets is difficult to debug. A number of common symptoms and possible solutions to internet connection issues with PSCAD are listed at the end of this section.

## Simulation
The PSCAD Simulation is included at FREEDM/PSCAD-Interface/pscad/simulation.psc. The simulation can be moved from this folder, but must always be in the same directory as the file psocket.c. The component files in the same directory are not required for the simulation to run and can be safely ignored. The include folder will be discussed in a separate section.

## Component Parameters
Two components named pscad_send and pscad_recv exist in the Simulation.:

![PSCAD-SEND](http://i.imgur.com/VHiAa.png)

![PSCAD-RECV](http://i.imgur.com/Y0syc.png)

The status output pin on both components should be disconnected. The data input pin to pscad_send are the PSCAD signals that are transmitted outside of the model to the Interface at each pscad_send time step. The data output pin from pscad_recv are the signals received from the Interface that correspond to the Broker commands. The initial input to pscad_recv has a 1-to-1 correspondence with these signals, and sets their initial value in the PSCAD model. This allows PSCAD to operate prior to receiving commands.

Open the pscad_send parameters:

![PSCAD-SEND Parameters](http://i.imgur.com/zcQW0.png)

Number of Inputs refers to the number of signals merged into the data input pin. Time Step refers to the period between two consecutive outbound packets. Time Delay refers to a period of inactivity prior to sending packets which allows the PSCAD model to stabilize at its initial condition. The values for these fields may not match the included image, but should not be changed, as ideal values have been chosen for the included Simulation.

IP Address refers to the IPv4 address of the linux machine that runs the Interface code. This is the same machine referred to as PSCAD in hostname.cfg. The IP Address is separated into four octets, and in this sample image the IP Address corresponds to 131.151.88.141. Change the IP Address fields to match the address of the Interface machine. Also change the Port Number field to the port number listed in hostname.cfg for the PSCAD entry.

Open the pscad_recv parameters:

![PSCAD-RECV Parameters](http://i.imgur.com/CGbhq.png)

These parameters are identical to pscad_send and should be configured in the same way. Note that the IP Address and Port Number parameters are meant to be identical to those listed in pscad_send.

## GFortan Configuration
FREEDM/PSCAD-Interface/pscad/include contains two header files that are not included in the default GFortran installation. These header files must be moved to the compiler's include folder for the simulation to compile. This include folder can be found at ProgramFiles/GFortran/version/include/. Move the content of the pscad include folder into the GFortran include folder.

## Common Errors
Note that it is impossible to run the PSCAD Simulation in isolated. Refer to the simulation section of this tutorial for further details. Therefore, these error messages may be encountered during a later part of the guide.

### User Source File does not exist
psocket.c is not in the same directory as simulation.psc - verify the files have been kept together, or obtain a new version of psocket.c from the repository.

### psocket.c:7:19: error: netdb.h: No such file or directory
netdb.h has not been moved from the pscad/include folder to the GFortran/version/include folder - move the file

### psocket.c:8:24: error: sys/socket.h: No such file or directory
socket.h has not been moved from the pscad/include/sys folder to the GFortran/version/include/src folder - move the file

### The simulation stalls or stops responding
The TCP Sockets are set to block until a connection is made to the Interface. If the simulation stalls, either the Interface code is not running or the pscad_send and pscad_recv components have not been configured to use the correct Interface IPv4 address. Run the Interface, or correct the IP Address and Port Number fields.

## Common Solutions
Check that Windows Firewall has not blocked PSCAD. PSCAD is not designed to work with TCP Sockets, and therefore it is blocked the first time it attempts to run a simulation. Adding the simulation.psc file to the firewall white list is necessary if the firewall prompt does not appear the first time you run the simulation.

Check that Windows Firewall has not re-blocked PSCAD. Because PSCAD is not designed to work with TCP Sockets, each PSCAD simulation is considered a separate program. If you move or rename the simulation, the firewall exception will no longer be valid, and the firewall will re-block PSCAD as a different program.

Verify that the problem is not with another component of the simulation environment. Two files are generated in the temporary folder created by PSCAD during simulation: pscad_send.txt and pscad_recv.txt. If these files show a series of GET and SET messages followed by some amount of data, and the timestamp at the top of the file corresponds to the current time, the simulation is working and another component has failed. Otherwise, these files may include debug information useful to determine why the PSCAD Simulation will not work.

# Running a PSCAD Simulation
There are three different executable in the FREEDM Simulation Environment:

    FREEDM/Broker/src/PosixBroker
    FREEDM/PSCAD-Interface/src/driver
    FREEDM/PSCAD-Interface/pscad/simulation

The Interface **driver** must be executed first. If it is not running, the Broker code will not work and the Simulation will freeze after a certain amount of time. **PosixBroker** and **simulation** can be executed in either order, and it is possible for one to run without the other. It is also not necessary for all PosixBroker instances to be running at the same time.

The following commands will run each executable:

    ./PosixBroker
    ./driver
    Select 'Compile and Run'

It is never necessary to restart the Interface driver. It should also not be necessary to restart the Broker instances. The linux machines can run in the background and still respond as expected to new runs of the PSCAD Simulation.

PosixBroker produces the most output that can be used to debug the system. Driver produces no output. The simulation outputs POutput (the signal sent to the Interface) and PCommand (the packet content received from the Broker).

If additional output is required for debug purposes, the following commands can be used:

    ./PosixBroker -v 6
    ./driver -v 7

The driver command in particular is an excellent way to test that PSCAD is able to communicate with the Interface.

## Common errors
The following errors are possible when running PosixBroker:

### Broken Pipe
This error message occurs when the Broker is unable to connect to the Interface server. The Interface is either not running or hostname.cfg does not include the correct hostname / port number for the Interface server.

### Exception in main():Port in use
This error occurs when the Broker attempts to use a port number that its machine has already reserved. Modify the hostname.cfg entry for the machine that causes the error to use a different port number.

### Exception in main():Permission denied
This error occurs when the Broker uses a system-restricted port (0-1023). Modify the hostname.cfg entry for the machine that causes the error to use a larger port number outside of the restricted range.

# Obtaining Support
The FREEDM-DGI authors are not required to respond to personal requests for help via e-mail. If there is an issue with the installation or use of the FREEDM-DGI software, open an issue on the github issue tracker to receive support. The issue tracker can be located [here](https://github.com/scj7t4/FREEDM/issues). Direct e-mail communication with a FREEDM-DGI author may not be acknowledged and is discouraged. Use the issue tracker for maximum support.