_CDeviceManager_ is the interface between broker modules and the device architecture. _CDeviceManager_ allows modules to add and remove devices from the DGI, access sets of devices through a convenient interface, and read device signals.

_CDeviceManager_ is a singleton, accessed through _CDeviceManager::Instance()__ and responsible for managing all of the devices attached to a DGI. It is not possible to copy _CDeviceManager_.


* how to retrieve device based on class & member function
* how to retrieve device based on string identifiers
* how to know what identifiers are available for devices & device signals
* documentation / sample usage of the device access functions (not covered above)