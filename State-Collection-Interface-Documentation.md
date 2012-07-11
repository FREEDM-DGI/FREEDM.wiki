##  Algorithm in State Collection:
The DGI State Collection module is implemented based on the Chandy-Lamport algorithm, which is used to collect consistent states of all participants in a distributed system. A consistent global state is one corresponding to a consistent cut. A consistent cut is left closed under the causal precedence relation. In another words, if one event is belongs to a cut, and all events happened before this event also belong to the cut, then the cut is considered to be consistent. The algorithm works as follows:
* The initiator starts state collection by recording its own states and broadcasting a marker out to other peers. At the same time, the initiator starts recording messages from other peers until it receives the marker back from other peers.
* Upon receiving the marker for the first time, the peer records its own state, forwards the marker to others (include the initiator) and starts recording messages from other peers until it receives the marker back from other peers.

The following diagram illustrates the Chandy-Lamport algorithm working on three nodes. The initiator is the leader node chosen by Group Management module in DGI. 

![Chandy-Lamport Algorithm](http://i.imgur.com/0KkVp.jpg)

## Data Structure in State Collection:
Marker: `std::pair<std::string, int>`. Marker is tracked by the local node’s UUID in addition to a locally incremented integer.
Collected states: `multimap <Marker, ptree>`. Collected states use the ptree structure and are recorded in multimap with marker’s version. Ptree is a data structure in Boost that stores an arbitrarily deeply nested tree of values, indexed at each level by some key. Each node of the tree stores its own value, plus an ordered list of its subnodes and their keys. The tree allows easy access to any of its nodes by means of a path, which is a concatenation of multiple keys. 
Based on different types of states (gateway, channel message and so on), different states will be prepared as ptree in the following way. 

* //channel message
* `m_state.put("sc.type", "Message");`
* `m_state.put("sc.transit.value", VALUE);`
* `m_state.put("sc.transit.source", SOURCE);`
* `m_state.put("sc.transit.destin", DESTINATION);`

* //TakeSnapshot()collects specific state for specific device by calling function in CPhysicalDeviceManager.cpp
* //valueType could be gateway for SST, generation for DRER, storage for DESD, drain for LOAD and state for FID 
* `m_state.put("sc.type", valueType);`
* `m_state.put("sc.gateway", VALUE);`
* `m_state.put("sc.source", SOURCE);`

## Functions in State Collection:
* Initiate(): The initiator use this function to start a state collection by recording its own states and broadcasting the marker out to all other peers. Currently, the initiator is the leader node chosen by the Group Management module. 
* TakeSnapshot (deviceType, valueType): This function is used to save a local state. Given the type of the device (deviceType) and the type of the value (valueType), request state will be recorded. Currently, the function is only implemented to read the one value for a specific device.

    float CDeviceDesd::GetStorage() const
    {
        // the signal name is "storage"
        return Get("storage");
    }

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

    TakeSnapshot(std::string deviceType, std::string valueType)
    {
    	   device::SettingValue PowerValue;
	   //calling GetValue function in CPhysicalDeviceManger.cpp to obtain state     
     //value of specific device
    	   PowerValue = m_phyDevManager->GetValue(deviceType, valueType, &device::SumValues);
	   //save local value into ptree m_curstate
	   m_curstate.put("sc.type", valueType);
	   m_curstate.put("sc.value", PowerValue);
	   m_curstate.put("sc.source", GetUUID());
    }

   Examples on different devices, those parameters are received from messages from other module requesting for specific device:  

    TakeSnapshot("SST", "gateway");
    TakeSnapshot("DRER", "generation");
    TakeSnapshot("DESD", "storage");
    TakeSnapshot("LOAD", "drain");
    TakeSnapshot("FID", "state");

* SendStateBack(): This function indicates peer has completed its local state collection and is called by peer to send its collected states to the initiator.
* HandleRead(): This function is called upon every incoming message. 
* StateResponse(): This function is called after the initiator has received states from all other peers and has completed its local state collection. All collected states will be separated into different kinds of strings: for example, string for gateway value, string for channel message. 

## State Collection Interface:
State Collection is a passive process, which won’t be started until receiving some special messages from other modules. It communicates with other modules through message passing.
The message should be created with contents of “request”, UUID of the node and module sending the request.
For example, if Load Balancing (lb) module tries to call State Collection (SC) for the gateway value, a message will be prepared like following:

* ` m_cs.m_submessages.put("sc", "request");`
* ` m_cs.m_submessages.put("sc.source", GetUUID());`
* ` m_cs.m_submessages.put("sc.module", "lb");`

Upon receiving such message, State Collection will start collecting states from all nodes. After completing state collection, collected states will be categorized into state string and transit string sending back to the requested module.
* ` m_.m_submessages.put(module, "CollectedState");`
* ` m_.m_submessages.put("CollectedState.gateway", gateWayValues_.str());`
* `m_.m_submessages.put("CollectedState.intransit", transitValues_.str());`