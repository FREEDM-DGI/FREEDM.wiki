This tutorial will demonstrate how to add a new simulation signal to the PSCAD simulation
that can be read by an instance of the FREEDM-DGI.  To aid the explanation, the tutorial
will provide an example on how to add a new DESD to the simulation model.

# Find the Device Signal Name
Each device in the FREEDM-DGI has a C++ class associated with it.  Each device class has a
different set of device signals that it recognizes.  For instance, an SST recognizes the
_gateway_ signal and a LOAD recognizes the _drain_ signal.  A device will not work if it
is specified with a signal name that it does not recognize..  The first step is then to
determine the set of signal names associated with the new simulation device.

A list of the possible device types can be found in [Broker/include/device/types]
(https://github.com/scj7t4/FREEDM/tree/master/Broker/include/device/types).  Each device
type has a list of accessor and mutator functions that manipulate its associated signals.
For the DESD, these functions are:

    /// Determine the energy storage of this DESD.
    SettingValue GetStorage() const;

    /// Increases the storage of this DESD by the specified amount.
    void StepStorage(const SettingValue step = 1.0);

The signal names associated with these functions can be located inside of the source file
in [Broker/src/device/types](https://github.com/scj7t4/FREEDM/tree/master/Broker/src/device/types).
The accessor functions make a call to IDevice::Get(string) and the mutator functions make
a call to IDevice::Set(string,float).  For both functions, the string in the function call
is a signal name recognized by the device type.  For the DESD:

    float CDeviceDesd::GetStorage() const
    {
        // the signal name is "storage"
        return Get("storage");
    }

    void CDeviceDesd::StepStorage(float step)
    {
        // the signal name is "storage"
        Set("storage", GetStorage() + step);
    }

Note that the accessor functions that call IDevice::Get(string) read the simulation state
while the mutator functions that call IDevice::Set(string,float) send a command to the
simulation.  Although both of these functions use the same signal name of "storage", these
are two different signals: one is an output, while the other is an input.