CDeviceManager is the interface between broker modules and the device architecture. CDeviceManager allows modules to access sets of devices and read device signals through a convenient interface. It's important to remember that the manager is responsible only for the devices attached to its DGI - you can't use this class to learn about the devices of another DGI in the system.

This page will cover the more commonly-used operations of CDeviceManager from the perspective of a broker module.

# Singleton

CDeviceManager is a singleton, accessed through _CDeviceManager::Instance()_. It is therefore not possible to copy CDeviceManager.

The following example obtains a reference to the device manager within local scope:

```C++
using namespace device;
CDeviceManager & manager = CDeviceManager::Instance();
```

But generally you will access the device manager "on the fly," as shown in the examples below.

# Retrieving and Using a Device

A device object (of type _IDevice::Pointer_) can be retrieved using _CDeviceManager::GetDevice_. This function expects a string containing the name of the device, as specified in the adapter specification.

For example, if the adapter specification contains the following device, and you want to know its current gateway value:

```
<entry index = "1">
    <device>MySstDevice</device>
    <signal>gateway</signal>
    <type>Sst</type>
</entry>
```

The following code gets an _IDevice::Pointer_ to the device, casts it to a _CDeviceSst::Pointer_, and finds the gateway:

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

Of course, you can only call _CDeviceManager::GetDevice_ with the string name of a device that you know is attached to the DGI. If the device does not exist, a warning will be logged and an invalid pointer will be returned. Attempting to dereference this pointer will cause a segfault. Similarly, you should only use _IDevice::Get_ when you are sure that the string parameter you are sending represents a valid signal for that device (as defined in the adapter specification); behavior when the device signal is invalid is adapter-defined, though it's reasonable to expect adapters to throw a _std::runtime_error_ on an invalid get operation (crashing the system).

# Working with Groups of Devices

The device manager provides several functions for working with groups of devices. They are presented here, in order of increasing abstraction.

## Get All Devices

You can use _CDeviceManager::begin_ and _CDeviceManager::end_ to iterate through all devices on the DGI. These functions operate in the expected manner and return objects of type _CDeviceManager::iterator_. The device manager internally keeps devices as a map from string name to device pointer; although the map is private, this representation is guaranteed due to the exposed iterators. Therefore, dereferencing a _CDeviceManager::iterator_ will return a _std::pair<std::string, IDevice::Pointer>_. The devices are sorted alphabetically in order of device name. The following example iterates over all devices on the DGI:

```C++
using namespace device;
CDeviceManager::iterator begin = CDeviceManager::Instance().begin();
CDeviceManager::iterator end = CDeviceManager::Instance().end();
for( CDeviceManager::iterator it = begin; it != end; ++it )
{
  std::pair<std::string, IDevice::Pointer> device = *it;
  // Do something with the <name, device> pair
}
```

## GetDevicesOfType

You can use _CDeviceManager::GetDevicesOfType_ to access a multiset containing every device of a particular type attached to the DGI. This is equivalent to iterating over the device manager and discarding devices that cannot be dynamically cast to a particular type. This operation can be performed in a typesafe manner using the following template function call:

```C++
using namespace device;
std::multiset<CDeviceDrer> drers = CDeviceManager::instance().GetDevicesOfType<CDeviceDrer>();
```

Additionally, an unsafe version accepting a string is provided:

```C++
using namespace device;
std::multiset<CDeviceDrer> drers = CDeviceManager::instance().GetDevicesOfType("Drer");
```

If you want to access all devices in the system without iterating over them, you can call this function templated on _IDevice_. (This is not possible with the string version of the function.)

## GetValues

_CDeviceManager::GetValues_ might be a bit unintuitive. You give it a type of device and a signal of that type of device, and it returns a multiset containing the value for that signal on every device of that type on the DGI. This is equivalent to calling _CDeviceManager::GetDevicesOfType_ and then calling a getter function on each of the returned devices. For example, if the DGI has four DESDs, each with storage 1.0, 1.0, 1.5, and 2.0, the following call would return a multimap containing those values:

```C++
using namespace device;
std::multiset<SignalValue> storage = CDeviceManager::Instance().GetValues<CDeviceDesd>(&CDeviceDesd::GetStorage);
```

Notice that you pass a pointer to the accessor method you want to use to get the signal value.

A less-safe version accepting strings is autogenerated at compile time.

```C++
using namespace device
std::multiset<SignalValue> storage = CDeviceManager::Instance().GetValues("Desd", "storage");
```

This version is expects to receive the signal exactly as written in the adapter specification. Passing a signal that is invalid for any attached device of that type leads to adapter-defined behavior.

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