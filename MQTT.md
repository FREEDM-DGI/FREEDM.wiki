# System Requirements
* Paho MQTT C Client (http://www.eclipse.org/paho/)
* Mosquitto MQTT Broker (http://www.eclipse.org/mosquitto/)

# Configuration Options
* `mqtt-id=DGI` This option is the unique identifier that the DGI uses when it communicates with the Mosquitto MQTT Broker. Because there are separate brokers for each of the DGI, this option does not need to be unique across multiple DGI instances. If this option is omitted, then the MQTT adapter will not be created when the DGI is started and MQTT devices will not work. Due to a limitation of Paho MQTT, the mqtt-id must not exceed 23 characters in length.
* `mqtt-address=tcp://localhost:1883`This option specifies the address of the MQTT broker for the DGI instance. The default port of the Mosquitto Broker is 1883, and the tcp:// header must always be included for the Paho MQTT implementation.
* `mqtt-subscribe=DESD` This repeatable option specifies which device types are supported for MQTT. The DGI will subscribe to all of the device types listed under this option when it starts with MQTT enabled.

# How to Run
1. Start the Mosquitto MQTT Broker
2. Set mqtt-id in freedm.cfg to some value
3. Set mqtt-address in freedm.cfg to the address of the machine running the broker
4. Set mqtt-subscribe in freedm.cfg for each of the device types that will be used
5. Start the DGI and look for the status message "MQTT client enabled"
6. Start all MQTT devices after the DGI has started running

Test code has been inserted into load balance to recognize and output when an MQTT device with the type DESD (case sensitive) connects to the broker. This output occurs every iteration of load balance and is hard to miss. Unless modifications are made to the code, no other MQTT device type will trigger output.

# Subscriptions
The DGI subscribes to the following topics:
* join/#
* leave/#
* _DEVTYPE_/+/JSON-DGI
* _DEVTYPE_/+/AOUT
* _DEVTYPE_/+/DOUT

The # and + wildcard characters relate to the hierarchical structure of MQTT topics which can be read about in more detail [here](https://www.eclipse.org/paho/files/mqttdoc/Cclient/wildcard.html). _DEVTYPE_ is not a string literal, but the list of device types specified using the `mqtt-subscribe=DEVTYPE` configuration option. For each _DEVTYPE_ specified using mqtt-subscribe, the DGI will subscribe to the JSON-DGI, AOUT, and DOUT topics for all devices with that device type.

## join
join is received when a device first connects to the MQTT broker and has the format `join/DeviceName`. When the DGI receives a join message, it allocates memory for the new device with DeviceName and publishes a `DeviceName/ACK` message in response. If a device with the identifier DeviceName exists, then the join message is dropped without sending the ack.

## leave
leave is received when a device chooses to disconnect or becomes unresponsive and has the format `leave/DeviceName`. When the DGI receives a leave message, it deallocates the memory for the device with the identifier DeviceName.

## JSON-DGI
JSON-DGI contains the device specification and is sent with the format `DEVTYPE/DeviceName/JSON-DGI` in response to a `DeviceName/ACK` message. The DGI expects the payload for this message to be a string that contains the JSON specification. This specification is converted into a property tree and used to create a new CDevice instance that can be accessed through the device manager. The JSON is interpretted as follows:

+ The **DEV_CHAR**, **AOUT**, and **DOUT** properties are stored as device states
+ The **AIN** and **DIN** properties are stored as device commands.
+ All remaining JSON properties are dropped and ignored.
+ If one of stored properties has an associated minimum or maximum value, then these values are stored as separate states. As an example, an AOUT/0 state with the name current will be stored as the three states current, current_minimum, and current_maximum. There is a bug in the current version of the code where device commands (AIN and DIN) minimum and maximum values are not retrievable because they are incorrectly stored as commands rather than states.
+ The unique identifier used for the device name is retrieved from the topic DeviceName rather than the JSON.
+ The special property **DEV_CHAR/Dev_Name** where Dev_Name is case sensitive is used to assign the type of the device. As an example, a device with a DEV_CHAR/DESD property would use the string DESD to access the device from the device manager.
+ All string properties except DEV_CHAR/Dev_Name are ignored and not stored in the DGI.

## AOUT
AOUT contains the value for a single analog state and has the format `DEVTYPE/DeviceName/AOUT/Index`. The payload for this message is a floating point number that corresponds to the most recent value of this state.

## DOUT
DOUT contains the value for a single digital state and has the format `DEVTYPE/DeviceName/DOUT/Index`. The payload for this message is a floating point number that corresponds to the most recent value of this state.

# Implementation Details
The DGI client is asynchronous and utilizes at least one additional hidden thread that is managed by the Paho MQTT implementation. When the DGI starts with MQTT enabled, it attempts to connect to the MQTT broker and will throw and exception if the broker is not running. An exception will also be thrown if the DGI loses connection with the broker during runtime.

The asynchronous implementation defines three callback functions: losing connection to the broker, successful publication of a message, and receiving a message. Because the Paho MQTT implementation utilizes C, it does not recognize C++ classes, and class member functions cannot be used to implement the callbacks. The CMqttAdapter class instead has three static member functions which implement these callbacks.

Another artifact of the C implementation is that Paho requires the message payload to remain in memory until it confirms the delivery of a message through the successful publication callback. The CMqttMessage class is used to contain the memory management in its constructor and destructor. A list of outstanding CMqttMessage objects are stored in the MQTT adapter, and objects are removed from this list only in the successful publication callback function. 

NCSU and Missouri S&T adopted different standards for referring to device properties. While Missouri S&T utilizes a unique string identifier when making queries into the device manager, NCSU utilizes a numeric index. Therefore, NCSU might sent a DESD/1/AOUT/0 message to refer to property 0 of the device DESD1. The AOUT/0 part of this message must be interpreted by the DGI as some human readable string value such as current. A map called s_IndexReference is used to handle conversion between these two values. This map is bidirectional and should be used whenever dealing with raw MQTT messages.