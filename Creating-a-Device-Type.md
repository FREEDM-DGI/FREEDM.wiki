This tutorial will demonstrate how to create a new device class within the FREEDM-DGI code base.  To aid
the explanation, the tutorial will detail an example implementation of a new device class with the name
`CDeviceExample`.  Each section of the tutorial will outline how to perform a single step of the device
creation process.  Each section will also contain a list of requirements that must not be violated for
integration of the device with the code base, and be concluded with the logic behind each requirement.

**Fundamental Requirements:**
* The device class name must have the prefix `CDevice`.  Therefore, `CExample` is an invalid class name.

The automatic code generation (`Broker/src/device/DeviceRegistrationGenerator.cpp`) assumes that each
device type uses this prefix.  If this requirement is violated, the string identifier for the device
type will be some nonsensical string.  As such, it will be impossible to refer to the device by its
string identifier in the device manager.

# Write the Class Header
Each device type is a C++ class that resides in its own header and its own implementation file.  The
first step is to define the class inside of a header file.  For the example class CDeviceExample:

1. Create a new header file `Broker/include/device/types/CDeviceExample.hpp`
1. Define a class `CDeviceExample` that inherits from `public virtual IDevice`
1. Place the CDeviceExample class inside `namespace freedm::broker::device`
1. Declare the typedef and constructor in the example code below
1. Redefine `IDevice::Get` and `IDevice::Set` to the private section of the class
1. Declare accessors and mutators for each signal associated with the new device

The CDeviceExample class has a signal `Readable` that it reads from some physical meter.  It also
has a signal `Writable` that it sends to some controllable device as a command.  Therefore, the
class definition includes an accessor for Readable and a mutator for Writable.  The following code
represents the content of `Broker/include/device/types/CDeviceExample.hpp`:

    // Broker/include/device/types/CDeviceExample.hpp

    #ifndef C_DEVICE_EXAMPLE_HPP
    #define C_DEVICE_EXAMPLE_HPP

    #include "IDevice.hpp"

    #include <string>

    #include <boost/shared_ptr.hpp>

    namespace freedm {
    namespace broker {
    namespace device {

    // the class must inherit from IDevice using public virtual
    class CDeviceExample
        : public virtual IDevice
    {
    public:
        // this typedef must exist for a boost::shared_ptr<ClassName>
        typedef boost::shared_ptr<CDeviceExample> Pointer;

        // this constructor must exist for these exact parameters
        CDeviceExample(const std::string device, IAdapter::Pointer adapter);

        // a virtual destructor is a good idea
        virtual ~CDeviceExample();

        // each state reading should have an accessor function
        SignalValue GetReadable() const;

        // each command should have a mutator function
        void SetWritable(const SignalValue value);
    private:
        // these functions should be redefined to private
        using IDevice::Get;
        using IDevice::Set;
    };

    } // namespace device
    } // namespace broker
    } // namespace freedm

    #endif

**Requirements:**
* The header file must be inside the folder `Broker/include/device/types/`

The automatic code generation uses the content of this directory to determine the devices that should be
included in the code base.  If the header is placed in a different directory, it will not be registered
as a device type.

* The filename of the header must be identical to the class name

The automatic code generation uses the filename to instantiate templated code.  If the filename differs
from the class name, the generated code will attempt to use a type that has not been defined for a
template parameter.  This will cause a number of weird compile errors.

* The header must use the extension `.hpp`

The automatic code generation removes the last four characters from the filename to remove its extension. 
It does not use a more intelligent method, although one is planned for a future release, and will remove
the wrong amount of characters if the extension is not four characters long.

* The `typedef Pointer` must be declared in the public space of the class

The devices are stored as `boost::share_ptr` in CDeviceManager and large portions of the code
will refer to `CDeviceExample::Pointer` when working with instances of the class.  If the typedef is
omitted, there will be a large number of compile errors.

# Write the Source File
The source file should be placed in `Broker/src/device/types/` to be consistent with the directory
structure used for the other device types.  For the example class CDeviceExample:

1. Create a new source file `Broker/src/device/types/CDeviceExample.cpp`
1. Place the content of the file in the `namespace freedm::broker::device`
1. Implement the constructor in the example code below
1. Use `IDevice::Get("signalName")` to implement each accessor function
1. Use `IDevice::Set("signalName", double)` to implement each mutator

The "signalName" in the `IDevice::Get` and `IDevice::Set` calls refers to the string identifier used
to refer to that variable in the XML specification files.  For instance, if the specification file
contained an entry for `<device>ExampleInstance<\device> <signal>Readable<\signal>` in its `<state>`
specification, then `Readable` would be the identifier for the the `IDevice::Get` function.  The
following code represents the content of `Broker/src/device/types/CDeviceExample.cpp`:

    // Broker/src/device/types/CDeviceExample.cpp

    #include "CDeviceExample.hpp"
    #include "CLogger.hpp"

    namespace freedm {
    namespace broker {
    namespace device {

    namespace {
    /// This file's logger.
    CLocalLogger Logger(__FILE__);
    }

    // the constructor should call its base class constructor in an initialization list
    CDeviceExample::CDeviceExample(const std::string device, IAdapter::Pointer adapter)
        : IDevice(device, adapter)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;
    }

    // an empty virtual destructor is good practice
    CDeviceExample::~CDeviceExample()
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;
    }

    // the accessor should call IDevice::Get with the string identifier for its signal name
    SignalValue CDeviceExample::GetReadable() const
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;
        return Get("Readable");
    }

    // the mutator should call IDevice::Set with the string identifier for its signal name
    void CDeviceExample::SetWritable(const SignalValue value)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;
        Set("Writable", value);
    }

    } // namespace device
    } // namespace broker
    } // namespace freedm

**Requirements:**
* The source file must be inside the folder `Broker/src/device/types/`

The file `Broker/src/device/CMakeLists.txt` searches the content of this directory to include new
device types during compilation.  If the source is placed in a different folder, it will not be
compiled with the rest of the FREEDM-DGI code base and result in link errors.

* The include for the class header file must include the `device/types/` prefix

CMakeLists.txt does not include the `device/types/` folder as part of its standard include path.
If the `device/types/` prefix is omitted, the compiler will not be able to locate the header as
its outside of a standard include path.  This will result in a compile error.

# CMake and Compilation
It is impossible for cmake to determine when a new device type has been added to the system.
Therefore, without this next step, cmake will fail to detect the new device type and refuse to
compile the new file `CDeviceExample.cpp`.

1. Navigate to `Broker/`
1. Run `cmake .`
1. Run `make`

Failure to follow this process will result in runtime errors when the code fails to recognize the
new device type.  The code will never recognize a new device type unless `cmake .` is run before
the next make command.

# Test the Implementation
PosixMain can be modified to test the implementation of the new device class:

1. Open `Broker/config/freedm.cfg`
1. Add the line `add-device=test:Example`
1. Open `Broker/src/PosixMain.cpp`
1. Locate the line `if (vm.count("add-device") > 0)`
1. After this if...else... statement closes (not before!):
1. Add the line `phyManager->GetDevicesOfType<device::CDeviceExample>().at(0)`
1. Recompile the code and run `./PosixBroker`

If the code compiles and runs, then the device class has been implemented.

# Using the Device Type
The device type can be used in templated function calls through its class name `CDeviceExample`.  A
pointer to an instance of the device type can be obtained through `CDeviceExample::Pointer`.  This
is the preferred method to use devices inside the FREEDM-DGI code.

If the device name must be stored in a string, and the requirements outlined in the above steps have
been met, the string identifier will be the class name `Example` without the CDevice prefix.  This
is also the string that will be used in freedm.cfg to create new instances of the device.  No extra
code must be included to make use of this short string identifier, it will be provided by the code
generation when a clean instance of the code is compiled.