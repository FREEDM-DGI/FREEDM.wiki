This doc is state collection updates with Google Protocol Buffer implementations.

## Protocol Buffer Basics
Protocol buffers provides a flexible, efficient, automated mechanism for serializing and retrieving structured data. The developer could define how the data could be structured in .proto files. Then the protocol buffer compiler is run to generate data access classes. Those classes could be used in the application to populate, serialize, and retrieve messages.

State Collection has a protocol buffers named StateCollection.proto [here](https://github.com/FREEDM-DGI/FREEDM/blob/master/Broker/src/messages/StateCollection.proto). It contains following seven types of messages.
* **MarkerMessage**
* **DeviceSingalStateMessage**
* **StateMessage**
* **DeviceSingalRequestMessage**
* **RequestMessage**
* **CollectedStateMessage** 
* **StateCollectionMessage**

## State Collection Functions
* HandleIncomingMessage: "Downcasts" incoming messages into a specific message type, and passes the message to an appropriate handler.
* HandleRequest: Handle **RequestMessage** from other modules. Extract type and value of devices and insert into a list with certain format.
* Initiate: Initiator records its local state and broadcasts marker to the peer node.
* TakeSnapshot: Record its local states according to the device list.
* HandleMarker: Handle **MarkerMessage**.
* SaveForward: Save its local state and send marker out.
* SendStateBack: Send its collected state back to the initiator. 
* HandleState: Handle **StateMessage** return back from the peer node.
* StateResponse: Handle collected states and prepare **CollectedStateMessage** back to the requested module. Following are signal types that has been defined by the current protocol buffers for CollectedStateMessage.

message CollectedStateMessage

    {
        repeated double gateway = 1;
        repeated double generation = 2;
        repeated double storage = 3;
        repeated double drain = 4;
        repeated double state = 5;
        required int32 num_intransit_accepts = 6;
    }

## State Collection API example:
Suppose Load Balance (LB) Module requests state collection.
### LB requests values from one device (**SST**) per node in the group:

    sc::StateCollectionMessage msg;
    sc::RequestMessage * submsg = msg.mutable_request_message();

    sc::DeviceSignalRequestMessage * subsubmsg = submsg->add_device_signal_request_message();
    submsg->set_module("lb");
    subsubmsg->set_type("Sst");
    subsubmsg->set_signal("gateway");

    ModuleMessage m;
    m.mutable_state_collection_message()->CopyFrom(msg);
    m.set_recipient_module("sc");

### LB requests values from multiple devices (**SST, DESD, DRER**) per node in the group:

    sc::StateCollectionMessage msg;
    sc::RequestMessage * state_request = msg.mutable_request_message();
    state_request->set_module("lb");

    sc::DeviceSignalRequestMessage * device_state;
    device_state = state_request->add_device_signal_request_message();
    device_state->set_type("Sst");
    device_state->set_signal("gateway");

    device_state = state_request->add_device_signal_request_message();
    device_state->set_type("Desd");
    device_state->set_signal("storage");

    device_state = state_request->add_device_signal_request_message();
    device_state->set_type("Drer");
    device_state->set_signal("generation");

    ModuleMessage m;
    m.mutable_state_collection_message()->CopyFrom(msg);
    m.set_recipient_module("sc");

## LB handles received states back

    HandleCollectedState(const sc::CollectedStateMessage &m)
    {
        ...
        //for SST device
        BOOST_FOREACH(float v, m.gateway())
        {
            //print out each gateway value from collected message
            Logger.Info << "Gateway value is " << v << std::endl;
        }

        //for DRER device
        BOOST_FOREACH(float v, m.generation())
        {
            //print out each generation value from collected message
            Logger.Info << "Generation value is " << v << std::endl;
        }

        //for DESD device
        BOOST_FOREACH(float v, m.storage())
        {
            //print out each storage value from collected message
            Logger.Info << "Storage value is " << v << std::endl;
        }
    }

In summary, state collection is used if you want to get the values for the devices (defined in the protocol buffer with corresponding signal type) located at each node in the group. Currently, the supported devices types in State Collection are **SST, DRER, DESD, LOAD** and **FID**. If you want to collect other devices or different signal for the device, first you have to figure out how the device will communicate with the DGI. Once the DGI could read the state of the device, State Collection could be extended to collect the new state by updating the protocol buffer message in StateCollection.proto, state response message in StateCollection.cpp, request message and received state back message in LoadBalance.cpp.

## State Collection API for collecting an extra new device (**OMEGA**) with signal type (**frequency**)
### In StateCollection.proto file under /src/messages, one line related with device (**OMEGA**) with signal type (**frequency**) should be added as follows:

message CollectedStateMessage

    {
        repeated double gateway = 1;
        repeated double generation = 2;
        repeated double storage = 3;
        repeated double drain = 4;
        repeated double state = 5;
        repeated double frequency = 6;
        required int32 num_intransit_accepts = 7;
    }

### In StateCollection.cpp, function StateResponse() will need to add following code to include the state of the device (**OMEGA**) with signal type (**frequency**):

    if (dssm.type() == "Sst")
    {
        if(dssm.count()>0)
        {
            csm->add_gateway(dssm.value());
        }
        else
        {
            csm->clear_gateway();
        }
    }
    else if (dssm.type() == "Drer")
    {
        if(dssm.count()>0)
        {
            csm->add_generation(dssm.value());
        }
        else
        {
            csm->clear_generation();
        }
    }
    else if (dssm.type() == "Desd")
    {
        if(dssm.count()>0)
        {
           csm->add_storage(dssm.value());
        }
        else
        {
           csm->clear_storage();
        }
    }
    else if (dssm.type() == "Omega")
    {
        if(dssm.count()>0)
        {
            csm->add_frequency(dssm.value());
        }
        else
        {
            csm->clear_frequency();
        }
    }


### When LB requests the state of the (**OMEGA**) device with (**SST, DESD, DRER**), requested message will need to add following code related with the (**OMEGA**) device in LoadBalance.cpp file:

    sc::StateCollectionMessage msg;
    sc::RequestMessage * state_request = msg.mutable_request_message();
    state_request->set_module("lb");

    sc::DeviceSignalRequestMessage * device_state;
    device_state = state_request->add_device_signal_request_message();
    device_state->set_type("Sst");
    device_state->set_signal("gateway");

    device_state = state_request->add_device_signal_request_message();
    device_state->set_type("Desd");
    device_state->set_signal("storage");

    device_state = state_request->add_device_signal_request_message();
    device_state->set_type("Drer");
    device_state->set_signal("generation");

    device_state = state_request->add_device_signal_request_message();
    device_state->set_type("Omega");
    device_state->set_signal("frequency");


### When LB handles received states back in LoadBalance.cpp file, the following code related with (**OMEGA**) with signal type (**frequency**) should be added:

    HandleCollectedState(const sc::CollectedStateMessage &m)
    {
        ...
        //for SST device
        BOOST_FOREACH(float v, m.gateway())
        {
            //print out each gateway value from collected message
            Logger.Info << "Gateway value is " << v << std::endl;
        }

        //for DRER device
        BOOST_FOREACH(float v, m.generation())
        {
            //print out each generation value from collected message
            Logger.Info << "Generation value is " << v << std::endl;
        }

        //for DESD device
        BOOST_FOREACH(float v, m.storage())
        {
            //print out each storage value from collected message
            Logger.Info << "Storage value is " << v << std::endl;
        }

        //for OMEGA device
        BOOST_FOREACH(float v, m.frequency())
        {
            //print out each frequency value from collected message
            Logger.Info << "Frequency value is " << v << std::endl;
        }
    }