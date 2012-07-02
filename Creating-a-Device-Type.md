This tutorial will demonstrate how to create a new device class within the FREEDM-DGI code base.  To aid
the explanation, the tutorial will detail an example implementation of a new device class with the name
'CDeviceExample'.  Each section of the tutorial will outline how to perform a single step of the device
creation process.  Each section will also contain a list of requirements that must not be violated for
integration of the device with the code base, and be concluded with the logic behind each requirement.

**Fundamental Requirements:**
* The device class name must have the prefix 'CDevice'.  Therefore, 'CExample' is an invalid class name.

The automatic code generation (Broker/src/device/DeviceRegistrationGenerator.cpp) assumes that each
device type uses this prefix.  If this requirement is violated, the string identifier for the device
type will be some nonsensical string.  As such, it will be impossible to refer to the device by its
string identifier, for instance, inside the freedm.cfg device specification.

# Write the Class Header
Each device type is a C++ class that resides in its own header and its own implementation file.  The
first step is to define the class inside of a header file.  For the example class CDeviceExample:

1. Create a new header file Broker/include/device/types/CDeviceExample.hpp
1. Define a class CDeviceExample that inherits from IDevice through public virtual inheritance
1. Place the CDeviceExample class inside of the freedm::broker::device namespace
1. Declare a typedef to boost::shared_ptr<CDeviceExample> with the identifier Pointer
1. Declare a constructor that takes a const Identifier and a IPhysicalAdapter::Pointer
1. Redefine IDevice::Get and IDevice::Set to the private section of the class
1. Declare accessors and mutators for each signal associated with the new device

The CDeviceExample class has a signal 'Readable' that it reads from some physical meter.  It also
has a signal 'Writable' that it sends to some controllable device as a command.  Therefore, the
class definition includes an accessor for Readable and a mutator for Writable.  The following code
represents the content of Broker/include/device/types/CDeviceExample.hpp:

    // Broker/include/device/types/CDeviceExample.hpp

    #ifndef C_DEVICE_EXAMPLE_HPP
    #define C_DEVICE_EXAMPLE_HPP

    #include "IDevice.hpp" // needed for the inheritance
    #include <boost/shared_ptr.hpp> // needed for the typedef

    namespace freedm {
    namespace broker {
    namespace device {

    // the class must inherit from IDevice using public virtual
    class CDeviceExample : public virtual IDevice
    {
    public:
        // this typedef must exist for a boost::shared_ptr<ClassName>
        typedef boost::shared_ptr<CDeviceExample> Pointer;

        // this constructor must exist for these exact parameters
        CDeviceExample(const Identifier device, IPhysicalDeviceAdapter::Pointer adapter);

        // a virtual destructor is a good idea
        virtual ~CDeviceExample();

        // each state reading should have an accessor function
        SettingValue GetReadable() const;

        // each command should have a mutator function
        void SetWritable(SettingValue value);
    private:
        // these functions should be redefined to private
        using IDevice::Get;
        using IDevice::Set;
    };

    } // namespace device
    } // namespace broker
    } // namespace freedm

    #endif