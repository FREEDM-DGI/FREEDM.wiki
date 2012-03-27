This tutorial describes the use of [CMake](http://www.cmake.org/). It is separated into sections for ease of reference:

# Compile the FREEDM DGI into an Executable
The entry point for CMake is _FREEDM/Broker/CMakeLists.txt_, which generates a makefile used to compile the FREEDM DGI. This file requires [Boost](http://www.boost.org/) headers and the following boost Binaries:

* Boost.System
* Boost.Thread
* Boost.ProgramOptions
* Boost.Serialization

Refer to the [Boost documentation](http://www.boost.org/doc/libs/1_47_0/more/getting_started/unix-variants.html) for details on how to configure Boost and build the required binaries, or install Boost using your system's package manager (e.g. apt-get or yum).

`Download and Build the Boost Binaries`

Once Boost has been installed, the BOOST\_ROOT environment variable must be set to the Boost libraries' root directory. If Boost was installed in _/usr/local/boost/_, then the following command will set this variable:

`export BOOST_ROOT=/usr/local/boost/`

Consider adding the command to _~/.bashrc_ so that it is exported each time you open your terminal. You may not need to export this variable if you installed Boost via a package manager.

The makefile used to build the FREEDM DGI must be generated using CMake. It can only be generated from the FREEDM DGI root directory, which is located at _FREEDM/Broker/_

`Navigate to FREEDM/Broker/`

The makefile is generated using the following command inside the _FREEDM/Broker/_ directory:

`cmake CMakeLists.txt`

If an error occurs, verify that you have followed the previous steps or contact a project contributor for assistance. Otherwise you will receive a message similar to:

> Build files have been written to: /home/tprfh7/FREEDM/Broker/src

A makefile will be created at _FREEDM/Broker/Makefile_ which can be used to compile the FREEDM DGI code. Compile the code from _FREEDM/Broker/_ with the following command:

`make`

When compilation completes, an executable will be created at _FREEDM/Broker/src/PosixBroker_ which can be used to run the FREEDM DGI. The executable must be run from the _src_ directory or it will not work properly.

# Configure the FREEDM DGI Compilation Process
Several compilation options exist that affect how the FREEDM DGI is built. These options can be displayed with their current values using the following command inside of _FREEDM/Broker/_

`cmake CMakeLists.txt -LH`

The sample line of output below names an option **USE_DEVICE_PSCAD** and lists its current value as **OFF**.

> // Enable the PSCAD simulation interface

> USE_DEVICE_PSCAD:BOOL=OFF

To enable this option, CMake will have to be used to generate a new makefile. The command would be:

`cmake CMakeLists.txt -DUSE_DEVICE_PSCAD=ON`

All options are set through the CMake command line argument **-DOPTION\_NAME=VALUE**. _OPTION\_NAME_ is determined through the call to `cmake CMakeLists.txt -LH` demonstrated above. _VALUE_ will most often be either **ON** or **OFF** depending on whether the option should be enabled or disabled.

Option settings are stored in the file _FREEDM/Broker/CMakeCache.txt_ and remembered between calls to CMake. This means that once you enable an option, that option will remained enabled until you either disable it or delete the cache file. Extending the previous example, _USE\_DEVICE\_PSCAD_ will be _ON_ each time you call CMake even if you omit the _-DUSE\_DEVICE\_PSCAD=ON_. The only way to disable this option is an explicit call to _-DUSE\_DEVICE\_PSCAD=OFF_.

# Adding a new Boolean CMake Option
Open _FREEDM/Broker/CMakeLists.txt_ in a text editor and navigate to the list of current options. The sample line below shows the line for the _USE\_DEVICE\_PSCAD_ option:

> option(USE_DEVICE_PSCAD "Enable the PSCAD simulation interface" OFF)

All option specifications have the same format of **option(OPTION\_NAME "description" DEFAULT\_VALUE)**. If you want to add _NEW\_OPTION_ which is _OFF_ until the user decides to enable it, append to the list of current options with the following line:

`option(NEW_OPTION "This is an exciting new option!" OFF)`

This line is sufficient to allow an option to be viewed, activated, and deactivated as presented in the section on how to configure the compilation process. However, the option is not visible outside of _CMakeLists.txt_.

If the _NEW\_OPTION_ should be visible inside the FREEDM DGI code, open the file _FREEDM/Broker/include/config.hpp.cmake_. Below is a sample line from this file for the _USE\_DEVICE\_PSCAD_ option:

> \#cmakedefine USE_DEVICE_PSCAD

This line will be translated by CMake into either _\#define USE\_DEVICE\_PSCAD_ if the option is enabled or _/\* USE\_DEVICE\_PSCAD \*/_ if the option is disabled. Therefore it is sufficient to add the following line to this file to complete the implementation of _NEW\_OPTION_:

`#cmakedefine NEW_OPTION`

When you want to use the _NEW\_OPTION_ inside the FREEDM DGI code, include _config.hpp_ and use _NEW\_OPTION_ as an ordinary macro:

`#include "config.hpp"`

`#ifdef NEW_OPTION do new option stuff #endif`