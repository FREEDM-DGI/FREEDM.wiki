This tutorial describes how to configure a PSCAD simulation to communicate with the simulation server.
It assumes that the simulation already has the _pscad\_send_ and _pscad\_recv_ components, and that
these components have already been configured to send and receive data signals.

# Download the Simulation

1. Download the simulation from [github](https://github.com/scj7t4/FREEDM/downloads).
2. Extract the _.psc_ file and the _psocket.c_ file to a new directory dedicated to the simulation.  The _.psc_ file contains the PSCAD simulation, which relies on the _psocket.c_ file to run.
3. Move the provided _.xml_ file to the `PSCAD-Interface/config/` folder of the machine running the simulation server.  This file has been configured to work with the provided simulation.

# Configure the PSCAD Simulation

1. Open the _.psc_ file.  This will require a machine that runs PSCAD and a PSCAD Educational license.
2. Locate the _send_ component shown below.
<br>![send_component](http://i.imgur.com/o0auq.png)<br>
3. Double-click on the box labeled _pscad\_send_ to access its properties.
<br>![send_properties](http://i.imgur.com/JBnAX.png)<br>
4. In the example, the component has been configured to connect to a simulation server located at 131.151.89.229:8000.  The IP address and port number fields should be modified to connect to the machine that will run the simulation server.  Note that the default values should not be used to prevent contention with other simulations run by the FREEDM-DGI team.
5. Locate the _recv_ component below and configure the _pscad\_recv_ box in the same manner.
<br>![recv_component](http://i.imgur.com/cFghc.png)<br>

# Configure the Simulation Server
1. Open the _.xml_ file downloaded earlier in the _PSCAD-Interface/config_ directory.
2. Locate the line `<adapter type = "simulation" port = "X">`.
3. Change the value of `port` to the port number used to configure both the _send_ and _recv_ components.
4. Locate the line(s) `<adapter type = "pscad" port = "Y">`.
5. Change the value(s) of `port` to the port number(s) specified by the FREEDM-DGI in its adapter specification file.
6. Open the _PSCAD-Interface/config/simserv.cfg_ file.
7. Add the line `xml=config/filename.xml` where _filename.xml_ is the name of the _.xml_ file included in the simulation download.
8. Remove or comment other lines that define the `xml=` key.

Example _.xml_ file:

    <root>
        <adapter type = "simulation" port = "5000">
            <state>
                <entry index = "1">
                    <device>DRER1</device>
                    <signal>generation</signal>
                </entry>
                <entry index = "2">
                    <device>LOAD1</device>
                    <signal>drain</signal>
                </entry>
                <entry index = "3">
                    <device>DESD1</device>
                    <signal>storage</signal>
                </entry>
                <entry index = "4">
                    <device>FID1</device>
                    <signal>state</signal>
                    <value>1</value>
                </entry>
                <entry index = "5">
                    <device>DRER2</device>
                    <signal>generation</signal>
                </entry>
                <entry index = "6">
                    <device>LOAD2</device>
                    <signal>drain</signal>
                </entry>
                <entry index = "7">
                    <device>DESD2</device>
                    <signal>storage</signal>
                </entry>
                <entry index = "8">
                    <device>FID2</device>
                    <signal>state</signal>
                    <value>1</value>
                </entry>
                <entry index = "9">
                    <device>DRER3</device>
                    <signal>generation</signal>
                </entry>
                <entry index = "10">
                    <device>LOAD3</device>
                    <signal>drain</signal>
                </entry>
                <entry index = "11">
                    <device>DESD3</device>
                    <signal>storage</signal>
                </entry>
                <entry index = "12">
                    <device>FID3</device>
                    <signal>state</signal>
                    <value>1</value>
                </entry>
            </state>
            <command>
                <entry index = "1">
                    <device>DESD1</device>
                    <signal>storage</signal>
                </entry>
                <entry index = "2">
                    <device>DESD2</device>
                    <signal>storage</signal>
                </entry>
                <entry index = "3">
                    <device>DESD3</device>
                    <signal>storage</signal>
                </entry>
            </command>
        </adapter>
        <adapter type = "pscad" port = "5001">
            <state>
                <entry index = "1">
                    <device>DRER1</device>
                    <signal>generation</signal>
                </entry>
                <entry index = "2">
                    <device>LOAD1</device>
                    <signal>drain</signal>
                </entry>
                <entry index = "3">
                    <device>DESD1</device>
                    <signal>storage</signal>
                </entry>
                <entry index = "4">
                    <device>FID1</device>
                    <signal>state</signal>
                </entry>
            </state>
            <command>
                <entry index = "1">
                    <device>DESD1</device>
                    <signal>storage</signal>
                </entry>
            </command>
        </adapter>
        <adapter type = "pscad" port = "5002">
            <state>
                <entry index = "1">
                    <device>DRER2</device>
                    <signal>generation</signal>
                </entry>
                <entry index = "2">
                    <device>LOAD2</device>
                    <signal>drain</signal>
                </entry>
                <entry index = "3">
                    <device>DESD2</device>
                    <signal>storage</signal>
                </entry>
                <entry index = "4">
                    <device>FID2</device>
                    <signal>state</signal>
                </entry>
            </state>
            <command>
                <entry index = "1">
                    <device>DESD2</device>
                    <signal>storage</signal>
                </entry>
            </command>
        </adapter>
        <adapter type = "pscad" port = "5003">
            <state>
                <entry index = "1">
                    <device>DRER3</device>
                    <signal>generation</signal>
                </entry>
                <entry index = "2">
                    <device>LOAD3</device>
                    <signal>drain</signal>
                </entry>
                <entry index = "3">
                    <device>DESD3</device>
                    <signal>storage</signal>
                </entry>
                <entry index = "4">
                    <device>FID3</device>
                    <signal>state</signal>
                </entry>
            </state>
            <command>
                <entry index = "1">
                    <device>DESD3</device>
                    <signal>storage</signal>
                </entry>
            </command>
        </adapter>
    </root>

# Running the Simulation

1. Start the simulation server with the command `./driver`.
2. Run the PSCAD simulation with the green arrow on the top toolbar.
3. Select `Yes` if the simulation warns that it will use a large amount of memory.

A turning gear icon will appear in the lower-right corner to indicate the simulation is running.  After some time, the current simulation time will appear in this corner below the gear icon.  If the simulation time never appears, and the message log does not indicate a compilation error, then the simulation has been misconfigured and cannot connect to the simulation server.  If the time advances, the connection has been formed.

# Debugging the Simulation

If the simulation does not appear to connect to the simulation server, then debug information can be retrieved from two log files created when the simulation runs.  Suppose the simulation resides in _simulation/multidev.psc_, then the log files will be in the _simulation/multidev.emt_ subdirectory with the file paths _simulation/multidev.emt/pscad_send.txt_ and _simulation/multidev.emt/pscad_recv.txt_.  Each file begins with a timestamp that indicates when the simulation last ran.  This time can be used to verify that the log corresponds to the time when the simulation failed to run.

If the simulation does connect to the simulation server, then debug output can be obtained through the simulation server using higher verbosity levels for debug output.  These levels range from 0 (none) to 8 (complete) and can be activated with the command line option `-v`.  The command `./driver -v8`, then, will cause the simulation server to produce its maximum amount of debug information.