It is no longer possible to add devices through _freedm.cfg_ in the latest version of the FREEDM-DGI.  Devices are introduced to the system through an XML specification file instead.  This file defines a set of adapters that will communicate with a remote peer to exchange device data.  The file is optional and can be omitted, but omission means that the FREEDM-DGI will run without devices.

# Create the Specification File
1. Create an empty XML file in the _Broker/config/_ directory.
2. Open the file _Broker/config/freedm.cfg_ and add the key `adapter-config=path/to/adapter.xml` where _adamter.xml_ is the name of new XML file.  Note that the path is relative to the _Broker/_ directory and not the _Broker/config/_ directory.  Thus, if the file is _Broker/config/adapter.xml_, the key should be `adapter-config=config/adapter.xml`.
3. Remove or comment existing references to `adapter-config` in _freedm.cfg_ as it can be specified at most once.

# Define the Adapter
1. Add the tag `<root>` to the XML file.
2. Add the tag `<adapter name = "X" type = "Y">` as a child of `<root>`.  The value for _name_ must be unique and cannot be shared by multiple adapters.  The type must correspond to one of the types listed below.

## RTDS Adapters
This adapter is defined with `type = "rtds"` where _rtds_ is case sensitive.  It defines an adapter that exchanges byte streams of floating point data with a remote peer.  This is the adapter to use if communicating with the FPGA.

## PSCAD Adapters
This adapter is defined with `type = "pscad"` where _pscad_ is case sensitive.  It defines an adapter that uses a line protocol to communicate with a remote peer.  All messages begin with a single word request and end with the line feed `\r\n`.  This is the adapter to use if communicating with a PSCAD simulation.

The file should now resemble:

    <root>
        <adapter name = "MyAdapter" type = "rtds">
        </adapter>
    </root>

# Define the State Data
The word **state** refers to a value produced by the remote peer and consumed by the FREEDM-DGI.  In other words, a meter reading from some device that is sent as an input to the FREEDM-DGI.  All of the state values sent by an adapter must be specified in the XML specification file.

1. Add the tag `<state>` as a child of the new `<adapter>`.
2. For each state variable, repeat the following steps:
3. Add a new tag `<entry index = "i">` under `<state>`.  The value of _i_ must begin with 1 for the first entry and be consecutive for subsequent entries.  This _index_ refers to the position of the state variable in an array if the adapter communicates with byte streams.  Therefore, for some adapters, the index must correspond to the actual position of the state variable in the data stream, whereas in other adapters the value is arbitrary.
4. Add the tag `<device>` under `<entry>`.  The value of this tag represents a unique identifier for some device in the system.  As each state variable belongs to some device, this tag specifies the name of the device associated with the next state variable.  The same device can be specified over multiple entries if that device has multiple state variables.
5. Add the tag `<signal>` under `<entry>`.  The value of this tag represents the name of the next state variable.  For instance, an SST device would have a _gateway_ signal to represent its net generation.  Note that the value for this tag is not arbitrary and each device has a set number of signals it recognizes.  The string identifiers for these signals can be found inside of the device implementation file as the value sent to the _IDevice::Get_ function.  The combination of the _device_ and _signal_ tags must be unique across all adapters as it is the key for each entry.
6. Add the tag `<type>` under `<entry>` and set its value to the string identifier of the FREEDM-DGI device class associated with the `<device>` tag.  A list of device classes is available in [Broker/include/device/types](https://github.com/scj7t4/FREEDM/tree/master/Broker/include/device/types) and the string identifiers are the class name without the prefix _CDevice_.  Therefore, if this entry specifies the _gateway_ state variable for a CDeviceSST, the tag would have the value _Sst_.

At this point the file should resemble:

    <root>
        <adapter name = "MyAdapter" type = "rtds">
            <state>
                <entry index = "1">
                    <device>MySstDevice</device>
                    <signal>gateway</signal>
                    <type>Sst</type>
                </entry>
            </state>
        </adapter>
    </root>

# Define the Command Data
The word **command** refers to a value produced by the FREEDM-DGI and consumed by the remote peer.  In other words, a command issued by the FREEDM-DGI to some physical device.  The command specification is identical to the state specification except it uses the tag `<command>` instead of `<state>`.  Refer to the above section on state data for the detailed steps of the specification.

At this point the file should resemble:

    <root>
        <adapter name = "MyAdapter" type = "rtds">
            <state>
                <entry index = "1">
                    <device>MySstDevice</device>
                    <signal>gateway</signal>
                    <type>Sst</type>
                </entry>
            </state>
            <command>
                <entry index = "1">
                    <device>MyDesd</device>
                    <signal>storage</signal>
                    <type>Desd</type>
                </entry>
            </command>
        </adapter>
    </root>

# Define the Construction Data
Each adapter type has a different set of values it requires to initialize itself.  All of these values are contained inside of an `<info>` tag located under `<adapter>`.  The exact content of the `<info>` tag will depend on the adapter type.

## RTDS and PSCAD Adapters
These adapters share the same the same construction data and thus the same `<info>` tag.

1. Add the tag `<info>` as a child of `<adapter>`.
2. Add the tag `<host>` as a child of `<info>`.  The value of this tag should be the hostname of the remote peer.  This hostname will be used to initialize a TCP socket connection with the peer when the adapter is constructed.
3. Add the tag `<port>` as a child of `<info>`.  The value of this tag should be the port number used to communicate with the remote peer.

At this point the file should resemble:

    <root>
        <adapter name = "MyAdapter" type = "rtds">
            <state>
                <entry index = "1">
                    <device>MySstDevice</device>
                    <signal>gateway</signal>
                    <type>Sst</type>
                </entry>
            </state>
            <command>
                <entry index = "1">
                    <device>MyDesd</device>
                    <signal>storage</signal>
                    <type>Desd</type>
                </entry>
            </command>
            <info>
                <host>r-facts3.device.mst.edu</host>
                <port>5001</host>
            </info>
        </adapter>
    </root>

# Beware of Exceptions
There are a large number of exceptions associated with the adapter specification due to the importance of correct configuration for runtime.  Most of these exceptions will occur immediately after the FREEDM-DGI is run.  If the FREEDM-DGI runs longer than several seconds, it can be assumed that the configuration was accepted and will produce no future errors.

The following rules must be followed to avoid exceptions:

1. The **name** attribute of each adapter must be unique.
2. The **type** attribute of each adapter must be one of listed, valid types.
3. Neither `<state>` nor `<command>` can be omitted.
4. Entries must begin with index 1 and indexes must be consecutive.
5. A `<device>` cannot be specified in multiple adapters.  Each `<device>` identifier must be restricted to a single adapter.  Within the adapter, the device can have any number of state variables.
6. The `<signal>` must be a string recognized by its associated device.
7. A `<device>` + `<signal>` pair must be unique and specified once across all entries in the specification. 
8. The `<type>` must be recognized by the system as a valid type.  The type should be the name of a device class located in the _Broker/include/device/types/_ folder without the prefix _CDevice_.

The one rule that is not checked when the FREEDM-DGI is initialized is to check if `<signal>` specifies a valid device signal.  An invalid signal identifier will not produce an error until the adapter attempts to send or receive data related to that signal.  For this reason, it is recommended that all of the signals be thoroughly checked after writing a new specification file.