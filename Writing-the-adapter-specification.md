It is no longer possible to add devices through _freedm.cfg_ in the latest version of the FREEDM-DGI.  Devices are introduced to the system through an XML specification file instead.  This file defines a set of adapters that will communicate with a remote peer to exchange device data.  The file is optional and can be omitted, but omission means that the FREEDM-DGI will run without devices.

# Create the Specification File
1. Create the XML file in the _Broker/config/_ directory.
2. Open _Broker/config/freedm.cfg_ to add the new specification file.
3. Add the key `adapter-config=path/to/adapter.xml` to _freedm.cfg_.  Note that the path is relative to the _Broker/_ directory and not the _Broker/config/_ directory.  Thus, if the file is _Broker/config/adapter.xml_, the key should be `adapter-config=config/adapter.xml`.
4. Remove or comment existing references to `adapter-config` in _freedm.cfg_ as it can be specified at most once.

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
3. Add a new tag `<entry index = "i">` under `<state>`.  The value of _i_ must begin with 1 for the first entry and be consecutive for subsequent entries.  This _index_ refers to the position of the state variable in an array if the adapter communicates with byte streams.  Therefore, for some adapters, the index must correspond to the actual position of the state variable, whereas in other adapters the value is arbitrary.