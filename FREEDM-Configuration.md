## System Requirements
This section lists system requirements for installation of the FREEDM-DGI. Because the FREEDM-DGI is a distributed system, it is not necessary that all requirements be met on a single machine. **Universal Requirements** must be met on each machine, **Broker Requirements** must be met on machines that use the *FREEDM/Broker* branch of code, **PSCAD-Interface Requirements** must be met on machines that use the *FREEDM/PSCAD-Interface* branch of code, and **Fabric Requirements** refer to an optional unsupported branch of code that manages the distributed systems through a single terminal.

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

### PSCAD-Interface Requirements:

- PSCAD V4.4 Educational Edition
- Boost 1.46 with binaries:
  - Boost.System
  - Boost.Thread
  - Boost.ProgramOptions

### Fabric Requirements:

- Fabric 1.3.1
- Python 2.7
- SSH access

## Installation Outline
This section gives an outline of the steps required to install each FREEDM-DGI component. Additional details on *hostname.cfg* and *cmake* are provided in later sections.

### Broker
    cd FREEDM/Broker
    edit hostname.cfg
    cmake CMakeLists.txt
    make

### PSCAD-Interface
    cd FREEDM/PSCAD-Interface
    edit hostname.cfg
    cmake CMakeLists.txt
    make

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