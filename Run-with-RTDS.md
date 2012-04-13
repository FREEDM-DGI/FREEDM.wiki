How to run FREEDM code when communicating with RTDS


In the Broker/config/samples directory, there are three example configuration files.  

freedm.cfg is for configure the whole DGI, such as what peer DGIs to link to and what devices it needs to create.  UUIDs are auto generated, so don’t worry about that.

An example for add-device:
add-device=gendev0:DRER    “gendev0” is the device id, and DRER is the device type.

“client-host” and “client-port” specifies the ip address and port number of the FPGA this DGI is connecting to.  

“fpga-message” gives the name of the file that specifies the data structure used for the communication between DGI and FPGA.  In our example, we created a file and named it FPGA.xml

FPGA.xml lets the DGI know the specifics about the data going and coming from FPGA, such how many values there will be, what they represent and what's the order, so DGI can create local tables to hold the data.  <State> section is for data coming from FPGA, and <command> section is for data going to FPGA.  

The example FPGA.xml has 4 values each for <state> and <command>.  Each value has an index, deviceID and key.  deviceID need to match the ones used in freedm.cfg.  Key is the signal name, such as powerLevel, current, etc.  

Do not worry about the third file, network.xml for now.

Create your own versions of freedm.cfg file and a FPGA.xml file in your Broker/config folder.

To compile, turn USE_DEVICE_RTDS option on by either editing CMakeList.txt in the Broker directory (change option USE_DEVICE_RTDS to ON), or through the command line at compile time by typing "cmake . USE_DEVICE_RTDS = ON".

Compile with make afterwards.

Caution: if you have compiled with the PSCAD option before, you have to remove CMakeCache.txt and then do a new cmake.  Simply redo cmake itself with RTDS on will not generate the right makefile for the rtds option. 

Common Errors:
Connection Refused:  This error occurs if the FPGA side is not running, or listening to the right port.
It could also be caused by wrong "client-host" and "client-port" details in freedm.cfg file under the Broker/config directory.

