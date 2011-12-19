1) install cmake
2) install perl (default on most machines)
3) install boost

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

cmake CMakeLists.txt in FREEDM/PSCAD-Interface
configure hostname.cfg
make
cd src
./driver

cmake CMakeLists.txt in FREEDM/Broker
configure hostname.cfg
make
cd src
./PosixBroker

ISSUES PENDING:
--PSCAD version will affect psocket.c
--PSCAD may not have the header files needed for psocket.c