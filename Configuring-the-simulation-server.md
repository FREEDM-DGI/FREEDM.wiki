The simulation server uses an XML configuration file to create a set of adapters that can be used
to access its stored tables.  A configuration file must be specified in `config/simserv.cfg` with
the key `xml=config/filename.xml`.  This tutorial describes how to create `config/filename.xml`
to configure the simulation server.

# How-To: Write the Device Specification
The XML specification file follows a strict format:

    <root>
        <adapter type="TYPE" port="PORT">
            <state>
                <entry index="INDEX">
                    <device>DEVICE</device>
                    <signal>SIGNAL</signal>
                    <value>VALUE</value>
                </entry>
            </state>
            <command>
                <entry index="INDEX">
                    <device>DEVICE</device>
                    <signal>SIGNAL</signal>
                    <value>VALUE</value>
                </entry>
            </command>
        </adapter>
    </root>

Each adapter must be specified under the "root" tag and be provided with a type and a port.
The port number must be unique and refers to the port the TCP server will listen to for
client connections.  The type specifies the type of adapter to create and in the current
build can be either "simulation", "pscad", or "rtds".  "simulation" refers to an adapter
that communicates with the PSCAD power simulation, "pscad" refers to an adapter to a DGI
instance configured to use the PSCAD adapter protocol, and "rtds" refers to an adapter to
a DGI instance configured to use the RTDS adapter protocol.

There is no hard limit on the number of adapters that can be specified.  There is also
no limit on how many instances of a specific adapter type can be specified.  It is possible,
for example, to create twelve different simulation adapters that communicate with twelve
concurrent PSCAD power simulations.  The variables from all simulations will be stored
together into a single state table.

Each adapter also follows a strict format:

            <state>
                <entry index="INDEX">
                    <device>DEVICE</device>
                    <signal>SIGNAL</signal>
                    <value>VALUE</value>
                </entry>
            </state>
            <command>
                <entry index="INDEX">
                    <device>DEVICE</device>
                    <signal>SIGNAL</signal>
                    <value>VALUE</value>
                </entry>
            </command>

The "state" tag specifies the variables read from the state table.  Regardless of the
adapter, the state table always refers to a physical meter reading.  This reading may be
either a simulated value (PSCAD) or an actual physical device.  The "command" tag specifies
the variables read from the command table.  This table also refers to power settings sent
by software to control the operation of some physical device. It is not possible to omit
either tag, and neither tag can be empty.

Each entry for a state or command table has the same format:

                <entry index="INDEX">
                    <device>DEVICE</device>
                    <signal>SIGNAL</signal>
                    <value>VALUE</value>
                </entry>

The index refers to the index of the data if it were sent as a byte stream of data.  Even
if the adapter does not send and receive byte streams, a valid index must be specified.
The index must begin with 1 and contain unique, consecutive integers.

The "device" and "signal" tags are both required and generate a unique identifier for an
entry in the device table.  If two entries are in the same table (state or command) and
have the same "device" and "signal" pair, even if they are in different adapters, they refer
to the same memory location.

The "value" tag is optional and specifies an initial value for the "device" and "signal" pair.
This value will be set in the device table when memory is allocated for the device signal.  If
the same device signal is specified in multiple entries, the value only needs to be specified
once.  It does not matter where the value is specified.  A value can also be specified multiple
times without error, so long as all of the <value> tags contain the same numeric value.  If a
device signal does not have an initial value, the <value> tag can be omitted.

Note that a device signal must be specified in each adapter that uses it.  This means there will
be a large number of duplicate "device" "signal" pairs in the specification.  Spend time when
writing the device specification file to make sure all of these duplicate entries have the same
spelling, as otherwise the device table will have an inconsistent state.

Examples for both DUSE_DEVICE_RTDS (config/samples/rtds.xml) and DUSE_DEVICE_PSCAD (config/samples/pscad.xml)
are provided in the PSCAD-Interface folder of the code.  These examples are configured for use with
the [slider simulation model](https://github.com/scj7t4/FREEDM/downloads) and can be used without
modification for this simulation file.  Merely note the port numbers specified in the XML files and
change the DGI and PSCAD configurations to use those port numbers.