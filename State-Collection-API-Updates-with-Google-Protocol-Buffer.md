## Protocol Buffer Basics
Protocol buffers provides a flexible, efficient, automated mechanism for serializing and retrieving structured data. The developer could define how the data could be structured in .proto files. Then the protocol buffer compiler is run to generate data access classes. Those classes could be used in the application to populate, serialize, and retrieve messages.

State Collection has a protocol buffers named StateCollection.proto [here](https://github.com/FREEDM-DGI/FREEDM/blob/master/Broker/src/messages/StateCollection.proto). It contains following seven types of messages.
* MarkerMessage
* DeviceSingalStateMessage
* StateMessage
* DeviceSingalRequestMessage
* RequestMessage
* CollectedStateMessage
* StateCollectionMessage

## State Collection Functions
* HandleIncomingMessage: "Downcasts" incoming messages into a specific message type, and passes the message to an appropriate handler.
* HandleRequest: Handle RequestMessage from other modules. Extract type and value of devices and insert into a list with certain format.
* Initiate: Initiator records its local state and broadcasts marker.
* TakeSnapshot: Record its local states according to the device list.
* HandleMarker:
* SaveForward:
* SendStateBack:
* HandleState:
* StateResponse:

## State Collection API example:
Suppose Load Balance (LB) Module requests state collection.
### LB requests values from one device per node in the group:

    sc::StateCollectionMessage msg;
    sc::RequestMessage * submsg = msg.mutable_request_message();

    sc::DeviceSignalRequestMessage * subsubmsg = submsg->add_device_signal_request_message();
    submsg->set_module("lb");
    subsubmsg->set_type("Sst");
    subsubmsg->set_signal("gateway");

    ModuleMessage m;
    m.mutable_state_collection_message()->CopyFrom(msg);
    m.set_recipient_module("sc");

### LB requests values from multiple devices per node in the group:

    sc::StateCollectionMessage msg;
    sc::RequestMessage * state_request = msg.mutable_request_message();
    state_request->set_module("lb");

    sc::DeviceSignalRequestMessage * device_state;
    device_state = state_request->add_device_signal_request_message();
    device_state->set_type("Sst");
    device_state->set_signal("generation");

    device_state = state_request->add_device_signal_request_message();
    device_state->set_type("Desd");
    device_state->set_signal("storage");

    device_state = state_request->add_device_signal_request_message();
    device_state->set_type("Drer");
    device_state->set_signal("generation");

    ModuleMessage m;
    m.mutable_state_collection_message()->CopyFrom(msg);
    m.set_recipient_module("sc");
