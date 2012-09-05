mention:
* singleton / how to get the instance
* how to retrieve device based on class & member function
* how to retrieve device based on string identifiers
* how to know what identifiers are available for devices & device signals
* documentation / sample usage of the device access functions (not covered above)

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

As of 12-8-2011, all devices created will be CDeviceDESD (Not pictured above)

## Accessing Devices

Devices are accessed through the CPhysicalDeviceManager instance. The physical device manager is available to any object which has access to a CPhysicalDeviceManager member variable. Modules which support access to this include State Collection and Load Balancing. Within a module that supports accessing PhysicalDevice manager, there are two methods of accessing devices:

* GetDevice - Fetches a device by device identifier
* GetDevicesOfType - Fetches all devices of the specified type

You can read more about manipulating the Physical Device Manager from its page in our doxygen: [CPhysicalDeviceManager](http://scj7t4.github.com/FREEDM/classfreedm_1_1broker_1_1CPhysicalDeviceManager.html)

### GetDevice

If you know the identifier of the device you want to access, you can manipulate it. Assuming m_phymanager is a member variable of the Physical Device Manager.

    m_phymanager->GetDevice("dev0")->Set("key",value);
    m_phymanager->GetDevice("dev0")->Get("key");

Get device returns a pointer to the device, or NULL if the device could not be found. Key is tied directly to a specific PSCAD setting and value always expects a double.

There are a couple caveats with this approach: a bad device identifier can cause segmentation faults, and the device returned by GetDevice is the very generic IPhysicalDevice type.

### GetDevicesOfType

This is the recommended method of accessing devices. Devices accessed through this function are returned as a list, and are of the type specifically specified by the template parameter. Once you access the correct item in the list, they can manipulated as above.

Assuming m_phymanager is a reference to a Physical Device Manager and DeviceType is a supported device type, the following code will manipulate all devices of DeviceType:

    CPhysicalDeviceManager::PhysicalDevice<DeviceType>::Container container;
    CPhysicalDeviceManager::PhysicalDevice<DeviceType>::iterator it, end;
    
    container = m_phymanager.GetDevicesOfType<DeviceType>();
    for( it = container.begin(), end = container.end(); it != end; it++ )
        (*it)->Set("key",value)
        (*it)->Get("key")

Replace DeviceType with the class name of a supported device type to manipulate different categories of devices.