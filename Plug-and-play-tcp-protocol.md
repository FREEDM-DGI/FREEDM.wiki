A couple of initial considerations:
* Where do the messages go?
    * The controller will send Hello messages to a preconfigured port that will be read by DGI's CAdapterFactory.  The controller's other messages shall be sent directly to a DGI's adapter using the StatePort specified in the DGI's Start message.
    * All of the DGI's messages must be sent over the client socket created when accepting the device controller's Hello message.
    * All communication is just ASCII, so byte order does not matter.

# Messages sent by DGI
## Start
DGI's CAdapterFactory is responsible for telling the device controller the port on which to communicate with the newly-created device adapter. The format is:

    Start\r\n
    StatePort: xxxxx\r\n
    \r\n

## Heartbeat
The heartbeat message does not exist in the TCP implementation. (The device controller will instead use the time since the last command packet was received as the heartbeat.) The DGI shall free its adapter when the controller times out. A timeout is defined as five seconds without receiving a state packet from the controller.

## PoliteDisconnect
DGI must decide whether to accept or reject a request from a device controller to go offline. The format for the two responses are:

    PoliteDisconnect\r\n
    Accepted\r\n
    \r\n

    PoliteDisconnect\r\n
    Rejected\r\n
    \r\n

## BadRequest
DGI may encounter an error and choose to terminate a connection when it receives a corrupt message from a device controller. It will always respond to the controller with an explanation before it closes the connection. These packets have the format:

    BadRequest\r\n
    Reason for failure\r\n
    \r\n

# Messages sent by Device Controller
## Hello
The device controller must indicate to CAdapterFactory the names and types of all of its devices. The packet shall be sent to a port on the DGI specified in a configuration file and its format shall be:

    Hello\r\n
    unique-name-of-controller\r\n
    Device1Type Device1Name\r\n
    Device2Type Device2Name\r\n
    …
    DeviceNType DeviceNName\r\n
    \r\n

## Heartbeat
The heartbeat message does not exist in the TCP implementation. The DGI will instead use the time since the last state packet was received as the heartbeat. The controller shall cease sending states and begin sending Hellos if the DGI times out. A timeout is defined as five seconds without receiving a command packet from the DGI.

## PoliteDisconnect
When the device controller wishes to politely disconnect, it will send the following packet to the session port specified by the DGI's Start message:

    PoliteDisconnect\r\n
    \r\n

If its request to disconnect is rejected, it must send device states at least once more before requesting another disconnect. In terms of the state diagram, it must transition to the active state before looping back on another quit request.

# Protocol Overview
When in the active state, the DGI and device controller take turns sending device packets. The device controller first sends a state message to DGI that contains the current values of its attached devices. DGI processes the states, and responds with a set of commands for each device. This exchange continues until the session is torn down. The controller will send these messages to the DGI's StatePort, as specified in its Start message.  The DGI shall respond on the same socket.

The first line of the packet differs depending on whether it is sent by the controller or by DGI. The controller shall send “DeviceStates\r\n” and the DGI shall send “DeviceCommands\r\n”. Otherwise, the format is identical. The version sent by the controller is:

    DeviceStates\r\n
    Device Signal Value\r\n
    Device Signal Value\r\n
    ...
    \r\n

An example sent by the DGI would be:

    DeviceCommands\r\n
    Device Signal Value\r\n
    Device Signal Value\r\n
    ...
    \r\n

The DGI must remember that the device name sent by the device controller is not the same as the device's name in DGI.  The DGI must internally store the device's name as the name of the device sent by the controller prefixed (or postfixed) with the port number of the adapter communicating with that controller.
The controller must guarantee that its list of devices in its Hello message is unique, and the DGI must refuse a connection from the controller if it sends two duplicate devices in its Hello message.

The state and command messages must explicitly specify state/command values for all devices on the controller.  Absent devices are BadRequests; the values do not default to 0.0f. The DGI may choose to not send a new command for a particular device signal. This signal must still be included in the DeviceCommands message, but its value may be set to NaN (not a number) to indicate that the value should not be changed.

# Defined Errors

In certain conditions, both sides can be doing everything correctly, so no BadRequest is warranted, yet a problem can still occur. In this case an error message shall be sent instead of a BadRequest. All defined errors must be handled as specified. Also, no errors may be sent asides from those specified here - this means you don't have to check every operation for an error, only those operations that could cause one of the specified errors.

## Errors sent by DGI

### Insufficient adapter ports

If the DGI does not have enough adapter ports to accept a controller, it shall send the following error:

    Error\r\n
    Insufficient adapter ports\r\n
    \r\n

When the controller receives this error, it shall attempt to reconnect on a regular basis.

### Duplicate session

If a controller disconnects and then promptly reconnects, the DGI may still have an adapter open for it. In this case the DGI shall send the following error:

    Error\r\n
    Duplicate session for <name of controller>\r\n
    \r\n

When the controller receives this error, it shall attempt to reconnect on a regular basis.

## Errors sent by Controller

Currently the controller is a perfect being and does not send any errors. If you wish your controller to send an Error, it needs to be added here.