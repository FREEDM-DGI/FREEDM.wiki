1) install cmake
2) install perl (default on most machines)

ERRORS:
1) hostname.cfg errors
...entries are not in there
...entry for current hostname is not there
......must match terminal 'hostname' output in DGI-N= field
2) boost libraries are not installed
  Unable to find the requested Boost libraries.

  Unable to find the Boost header files.  Please set BOOST_ROOT to the root
  directory containing Boost or BOOST_INCLUDEDIR to the directory containing
  Boost's headers.

ROUTES:
-install boost package (libboost-all-dev) 1.44.0 or newer
-download boost source
--configure it
--bjam it
--set lib path

cmake CMakeLists.txt in FREEDM/PSCAD-Interface
make
cd src
modify simserv.cfg
./driver

cmake CMakeLists.txt in FREEDM/Broker
configure hostname.cfg
make
cd src
./PosixBroker

(HUGE LIST OF HORRIFIC hostname.cfg ERRORS)
