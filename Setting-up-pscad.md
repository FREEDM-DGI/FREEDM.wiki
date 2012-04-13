# PSCAD Interface Installation
The Interface code has been designed to mimic the Broker code. Therefore, the installation procedure for the two components is identical. First obtain the required boost libraries and header files. Navigate to the Interface base directory at FREEDM/PSCAD-Interface. The PSCAD interface can be built by invoking

    cmake .
    make

# Configuring FREEDM

Make sure that your freedm.cfg's client-host directive is set to the computer which will be running the PSCAD-Interface server. The default port for the client-port directive is port 4000. However, each DGI will need to be assigned a unique port to connect to the PSCAD-Interface with. The simpliest way to do this is to have the first machine connect to port 4000, the second to 4001, and so on. Additionally verify the the device used in each FREEDM.cfg is a unique identifier for a single device in your simulation.

# PSCAD Simulation Configuration
Configuration of the PSCAD Simulation is the second hardest part of the installation procedure. The integration of PSCAD with TCP Sockets is difficult to debug. A number of common symptoms and possible solutions to internet connection issues with PSCAD are listed at the end of this section.

## Simulation
The PSCAD Simulation is included at FREEDM/PSCAD-Interface/pscad/simulation.psc. The simulation can be moved from this folder, but must always be in the same directory as the file psocket.c. The component files in the same directory are not required for the simulation to run and can be safely ignored. The include folder will be discussed in a separate section.

## Component Parameters
Two components named pscad_send and pscad_recv exist in the Simulation.:

![PSCAD-SEND](http://i.imgur.com/VHiAa.png)

![PSCAD-RECV](http://i.imgur.com/Y0syc.png)

The status output pin on both components should be disconnected. The data input pin to pscad_send are the PSCAD signals that are transmitted outside of the model to the Interface at each pscad_send time step. The data output pin from pscad_recv are the signals received from the Interface that correspond to the Broker commands. The initial input to pscad_recv has a 1-to-1 correspondence with these signals, and sets their initial value in the PSCAD model. This allows PSCAD to operate prior to receiving commands.

Open the pscad_send parameters:

![PSCAD-SEND Parameters](http://i.imgur.com/zcQW0.png)

Number of Inputs refers to the number of signals merged into the data input pin. Time Step refers to the period between two consecutive outbound packets. Time Delay refers to a period of inactivity prior to sending packets which allows the PSCAD model to stabilize at its initial condition. The values for these fields may not match the included image, but should not be changed, as ideal values have been chosen for the included Simulation.

IP Address refers to the IPv4 address of the linux machine that runs the Interface code. This is the same machine referred to as PSCAD in hostname.cfg. The IP Address is separated into four octets, and in this sample image the IP Address corresponds to 131.151.88.141. Change the IP Address fields to match the address of the Interface machine. Also change the Port Number field to the port number listed in hostname.cfg for the PSCAD entry.

Open the pscad_recv parameters:

![PSCAD-RECV Parameters](http://i.imgur.com/CGbhq.png)

These parameters are identical to pscad_send and should be configured in the same way. Note that the IP Address and Port Number parameters are meant to be identical to those listed in pscad_send.

## GFortan Configuration
FREEDM/PSCAD-Interface/pscad/include contains two header files that are not included in the default GFortran installation. These header files must be moved to the compiler's include folder for the simulation to compile. This include folder can be found at ProgramFiles/GFortran/version/include/. Move the content of the pscad include folder into the GFortran include folder.

## Common Errors
Note that it is impossible to run the PSCAD Simulation in isolated. Refer to the simulation section of this tutorial for further details. Therefore, these error messages may be encountered during a later part of the guide.

### User Source File does not exist
psocket.c is not in the same directory as simulation.psc - verify the files have been kept together, or obtain a new version of psocket.c from the repository.

### psocket.c:7:19: error: netdb.h: No such file or directory
netdb.h has not been moved from the pscad/include folder to the GFortran/version/include folder - move the file

### psocket.c:8:24: error: sys/socket.h: No such file or directory
socket.h has not been moved from the pscad/include/sys folder to the GFortran/version/include/src folder - move the file

### The simulation stalls or stops responding
The TCP Sockets are set to block until a connection is made to the Interface. If the simulation stalls, either the Interface code is not running or the pscad_send and pscad_recv components have not been configured to use the correct Interface IPv4 address. Run the Interface, or correct the IP Address and Port Number fields.

## Common Solutions
Check that Windows Firewall has not blocked PSCAD. PSCAD is not designed to work with TCP Sockets, and therefore it is blocked the first time it attempts to run a simulation. Adding the simulation.psc file to the firewall white list is necessary if the firewall prompt does not appear the first time you run the simulation.

Check that Windows Firewall has not re-blocked PSCAD. Because PSCAD is not designed to work with TCP Sockets, each PSCAD simulation is considered a separate program. If you move or rename the simulation, the firewall exception will no longer be valid, and the firewall will re-block PSCAD as a different program.

Verify that the problem is not with another component of the simulation environment. Two files are generated in the temporary folder created by PSCAD during simulation: pscad_send.txt and pscad_recv.txt. If these files show a series of GET and SET messages followed by some amount of data, and the timestamp at the top of the file corresponds to the current time, the simulation is working and another component has failed. Otherwise, these files may include debug information useful to determine why the PSCAD Simulation will not work.

# Running a PSCAD Simulation
There are three different executable in the FREEDM Simulation Environment:

    FREEDM/Broker/src/PosixBroker
    FREEDM/PSCAD-Interface/src/driver
    FREEDM/PSCAD-Interface/pscad/simulation

The Interface **driver** must be executed first. If it is not running, the Broker code will not work and the Simulation will freeze after a certain amount of time. **PosixBroker** and **simulation** can be executed in either order, and it is possible for one to run without the other. It is also not necessary for all PosixBroker instances to be running at the same time.

The following commands will run each executable:

    ./PosixBroker
    ./driver
    Select 'Compile and Run'

It is never necessary to restart the Interface driver. It should also not be necessary to restart the Broker instances. The linux machines can run in the background and still respond as expected to new runs of the PSCAD Simulation.

PosixBroker produces the most output that can be used to debug the system. Driver produces no output. The simulation outputs POutput (the signal sent to the Interface) and PCommand (the packet content received from the Broker).

If additional output is required for debug purposes, the following commands can be used:

    ./PosixBroker -v 6
    ./driver -v 7

The driver command in particular is an excellent way to test that PSCAD is able to communicate with the Interface.

## Common errors
The following errors are possible when running PosixBroker:

### Broken Pipe
This error message occurs when the Broker is unable to connect to the Interface server. The Interface is either not running or hostname.cfg does not include the correct hostname / port number for the Interface server.

### Exception in main():Port in use
This error occurs when the Broker attempts to use a port number that its machine has already reserved. Modify the hostname.cfg entry for the machine that causes the error to use a different port number.

### Exception in main():Permission denied
This error occurs when the Broker uses a system-restricted port (0-1023). Modify the hostname.cfg entry for the machine that causes the error to use a larger port number outside of the restricted range.