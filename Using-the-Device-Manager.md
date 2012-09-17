_CDeviceManager_ is the interface between broker modules and the device architecture. _CDeviceManager_ allows modules to add and remove devices from the DGI, access sets of devices through a convenient interface, and read device signals.

_CDeviceManager_ is a singleton, accessed through _CDeviceManager::Instance()_ and responsible for managing all of the devices attached to a DGI. It is not possible to copy _CDeviceManager_.

# Retrieving a Device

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
device::IDevice::Pointer devPtr = device::CDeviceManager::Instance().GetDevice("MySstDevice");
device::CDeviceSst::Pointer sstPtr = device::device_cast<device::CDeviceSst>(devPtr);
SignalValue gateway = sstPtr->GetGateway();
```

You can also avoid the cast by passing a string to _IDevice::Get_, at the expense of compile-time error checking:

```C++
device::IDevice::Pointer devPtr = device::CDeviceManager::Instance().GetDevice("MySstDevice");
SignalValue gateway = devPtr->Get("gateway");
```

* how to retrieve device based on class & member function
* how to retrieve device based on string identifiers
* how to know what identifiers are available for devices & device signals
* documentation / sample usage of the device access functions (not covered above)