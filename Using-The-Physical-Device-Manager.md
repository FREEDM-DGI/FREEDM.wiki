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
