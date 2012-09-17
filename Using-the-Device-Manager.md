_CDeviceManager_ is the interface between broker modules and the device architecture. _CDeviceManager_ allows modules to access sets of devices through a convenient interface and read device signals.

This page will cover the more commonly-used operations of _CDeviceManager_ from the perspective of a broker module.

# Singleton

_CDeviceManager_ is a singleton, accessed through _CDeviceManager::Instance()_ and responsible for managing all of the devices attached to a DGI. It is therefore not possible to copy _CDeviceManager_.

The following example obtains a reference to the device manager within local scope:

```C++
using namespace device;
CDeviceManager & manager = CDeviceManager::Instance();
```

But generally you will access the device manager "on the fly," as shown in the examples below.

# Retrieving and Using a Device

A device object (of type _IDevice::Pointer_) can be retrieved using _CDeviceManager::GetDevice_. This function expects a string containing the name of the device, as specified in the adapter specification.

For example, if the adapter specification contains the following device:

```
<entry index = "1">
    <device>MySstDevice</device>
    <signal>gateway</signal>
    <type>Sst</type>
</entry>
```

Say you want to know the current gateway value of this device. You can then get an _IDevice::Pointer_ to the device, cast it to a _CDeviceSst::Pointer_, and find the gateway with the following code:

```C++
using namespace device;
IDevice::Pointer devPtr = CDeviceManager::Instance().GetDevice("MySstDevice");
CDeviceSst::Pointer sstPtr = device_cast<CDeviceSst>(devPtr);
SignalValue gateway = sstPtr->GetGateway();
```

You could also avoid the cast by passing a string to _IDevice::Get_, at the expense of compile-time error checking:

```C++
using namespace device;
IDevice::Pointer devPtr = CDeviceManager::Instance().GetDevice("MySstDevice");
SignalValue gateway = devPtr->Get("gateway");
```

Of course, you can only call _CDeviceManager::GetDevice_ with the string name of a device that you know is attached to the DGI. If the device does not exist, a warning will be logged and an invalid pointer will be returned. Attempting to dereference this pointer will cause a segfault. Similarly, you should only use _IDevice::Get_ when you are sure that the string parameter you are sending represents a valid signal for that device (as defined in the adapter specification); behavior when the device signal is invalid is adapter-defined.

# Working with Sets of Devices

- This section is a work in progress!

## GetDevicesOfType

You can use _CDeviceManager::GetDevicesOfType_ to access a vector containing every device of a particular type attached to the DGI.

## GetValueVector

_CDeviceManager::GetValueVector_ returns

## GetNetValue

_CDeviceManager::GetNetValue_ is a convenient way to add up the total value of all signals for a particular type of device. It's basically the same as summing all the terms returned by _CDeviceManager::GetValueVector_, but with nicer syntax. For example, the following retrieves the total generation of all DESDs on the DGI:

```C++
using namespace device;
SignalValue totalGen = CDeviceManager::Instance().GetNetValue<CDeviceDrer>(&CDeviceDrer::GetGeneration);
```

A less-safe version accepting strings is also provided:

```C++
using namespace device;
SignalValue totalGen = CDeviceManager::Instance().GetNetValue("Drer", "generation");
```