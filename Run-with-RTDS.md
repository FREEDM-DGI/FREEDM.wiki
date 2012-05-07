This page explains how to run FREEDM with the RTDS interface.  It assumes you're already familiar with the content of the main [FREEDM Configuration](https://github.com/scj7t4/FREEDM/wiki/FREEDM-Configuration) page.  Specifically, you should have already copied the configuration file examples from /Broker/config/samples up to /Broker/config.

# freedm.cfg

Set “client-host” and “client-port” to specify the IP address and port number of the FPGA this DGI is connecting to.  Note that these are the same options used to specify the address of the PSCAD client in PSCAD mode.

“fpga-message” gives the name of the file that specifies the data structure used for the communication between DGI and FPGA.  In our example, we created a file and named it FPGA.xml.  If you want to switch between multiple FPGA configuration files, you can change the value of fpga-message in freedm.cfg without needing to recompile anything.  Please note that the path to this file is relative to the PosixBroker executable in FREEDM/Broker:

    #file name of FPGA message specification
    fpga-message=./config/FPGA.xml

# FPGA.xml

## Changes in 1.1.1

In version 1.1.1 the FPGA.xml file has been expanded to allow for FIDs other devices to be manipulated by the system. Your old RTDS configuration simply needs to be wrapped in an `<rtds>` tag if you don't plan on using any FPGAs with your device. A sample of the new format is available in config/samples both with FIDs (FPGA-FID.xml) and without (FPGA.xml)

## About FPGA.xml

FPGA.xml lets the DGI know the specifics about the data going and coming from FPGA, such how many values there will be, what they represent and the order they will come in.  This allows the DGI to create local tables to hold the data.  The `<state>` section is for data coming from FPGA, and `<command>` section is for data going to the FPGA.

The example FPGA.xml has four values each for both the `<state>` and `<command>` sections, corresponding to the four devices in the example freedm.cfg file.  Each value has an index, deviceID, and key.  deviceID needs to match the names of the devices used in freedm.cfg.  Key is the signal name, such as powerLevel, current, etc.  Devices are allowed to have multiple keys.

## Using FIDs

FIDs belong as special sections in the FPGA.xml file. Here is a sample of an FID:

    <fid0>
      <host>127.0.0.1</host>
      <port>3889</port>
      <state>
        <entry index = "1">
          <device>fid0</device>
          <key>state</key>
        </entry>
      </state>
      <command>
        <entry index = "1">
          <device>fid0</device>
          <key>state</key>
        </entry>
      </command>
    </fid0>

The above is a sample configuration for an FID named fid0. Note that the outer tag and the value of the device tag are identical. Furthermore, notice that FIDs have two extra tags on top of your normal RTDS configuration: host and port. These extra tags specify where the FID should read its values from, and is a separate connection from the RTDS connected devices. The value "state" should indicate whether the FID is closed (1) or open (0). As many FIDs as desired can be specified as desired, but each should have their own section. Note that the behavior in 1.1.1 is for a node to stop migrations when all of its FIDs are offline.

# CMake

To compile:

    cd FREEDM/Broker
    cmake . DUSE_DEVICE_RTDS=ON
    make clean
    make

Caution: If you have compiled with the PSCAD option before, you must explicitly turn this off:

    cmake . DUSE_DEVICE_RTDS=ON DUSE_DEVICE_PSCAD=OFF

We do NOT recommend editing settings directly in CMakeLists.txt.

# Common Errors

## Connection Refused 

This error occurs if the FPGA side is not running, or not listening on the right port. It could also be caused by incorrect "client-host" and "client-port" details in freedm.cfg.