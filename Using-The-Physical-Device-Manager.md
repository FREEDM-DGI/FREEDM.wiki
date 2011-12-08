![The Physical Device Manager And Related Classes](http://i.imgur.com/QsKCU.png)

[Full Image (12-8-2011)](http://i.imgur.com/QsKCU.png)

## PDM Architecture

The Physical Device Manager (PDM) is divided into several sub-components:

* Physical Device Manager
* Device Factory
  * Generic Factory - Generates devices that use the CDeviceGeneric controller interface
  * PSCAD Factory - Generates devices that use the CDevicePSCAD controller interface
* Device Types
  * IDevicePV (Solar Panels)
  * IDeviceLoad (Controllable Load)
  * IDeviceBattery (Battery / DESD)
* Controller Interfaces
  * CDeviceGeneric - Uses a STL Map as a medium to get/set values
  * CDevicePSCAD - Uses the CLineClient to communicate get and set commands to access values in a PSCAD Simulation

Communication with PSCAD is done through the "LineClient," an interface which marshals the the get and set commands into a format which PSCAD can respond to. This system is composed of four components:

* A device using the CDevicePSCAD controller interface
* The CLineClient which provides a socket interface to the CLineServer
* CLineServer which acts as a proxy/middleman for accessing the vectors of data used by PSCAD. Both PSCAD and a DGI instance 
will connect to the CLineServer.
* PSCAD Simulation using the LineClient modules to perform I/O with the DGI system.

## Initializing Devices

Devices can be added by the "add-devices" program options / configuration option keyword. Devices can be added to the system, using their PSCAD identifier. For example, using following commands in freedm.cfg:

     add-device=dev0
     add-device=dev1

In order to use the LineClient and PSCAD devices, one must enable the USE_DEVICE_PSCAD compiler option. See the [[CMake Tutorial]] article for information on how to enable the USE_DEVICE_PSCAD. As of 12-8-2011, this option is off by default. Additionally, when using the USE_DEVICE_PSCAD option, the "lineclient-host" and "lineclient-port" options must be set and the LineServer must be running before starting DGI instances.

## Accessing Devices