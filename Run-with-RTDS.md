This page explains how to run FREEDM with the RTDS interface.  It assumes you're already familiar with the content of the main [FREEDM Configuration](https://github.com/scj7t4/FREEDM/wiki/FREEDM-Configuration) page.  Specifically, you should have already copied the configuration files from /Broker/config/samples up to /Broker/config.

# freedm.cfg

Set “client-host” and “client-port” to specify the IP address and port number of the FPGA this DGI is connecting to.  Note that these are the same options used to specify the address of the PSCAD client in PSCAD mode.

“fpga-message” gives the name of the file that specifies the data structure used for the communication between DGI and FPGA.  In our example, we created a file and named it FPGA.xml.  If you want to switch between multiple FPGA configuration files, you can change the value of fpga-message in freedm.cfg without needing to recompile anything.  Please note that the path to this file is relative to the PosixBroker executable in FREEDM/Broker:

    #file name of FPGA message specification
    fpga-message=./config/FPGA.xml

# FPGA.xml

FPGA.xml lets the DGI know the specifics about the data going and coming from FPGA, such how many values there will be, what they represent and the order they will come in.  This allows the DGI to create local tables to hold the data.  The <state> section is for data coming from FPGA, and <command> section is for data going to the FPGA.

The example FPGA.xml has four values each for both the `<state>` and `<command>` sections, corresponding to the four devices in the example freedm.cfg file.  Each value has an index, deviceID, and key.  deviceID needs to match the names of the devices used in freedm.cfg.  Key is the signal name, such as powerLevel, current, etc.  Devices are allowed to have multiple keys.  However, for the FREEDM 1.1 release, the only supported key type is powerLevel.

# CMake

To compile:

    cd FREEDM/Broker
    cmake . DUSE_DEVICE_RTDS=On
    make clean
    make

You might prefer to instead turn on USE_DEVICE_RTDS in Broker/CMakeLists.txt, after which you can simply run `cmake .` instead of `cmake . DUSE_DEVICE_RTDS=On`

Caution: If you have compiled with the PSCAD option before, you must explicitly turn this off:

    cmake . DUSE_DEVICE_RTDS=On DUSE_DEVICE_PSCAD=Off

Or, again, by turning it off in Broker/CMakeLists.txt and then running `cmake .`

See the [[CMake-Tutorial]] for further assistance with CMake.

# Common Errors

## Connection Refused 

This error occurs if the FPGA side is not running, or not listening on the right port. It could also be caused by incorrect "client-host" and "client-port" details in freedm.cfg.