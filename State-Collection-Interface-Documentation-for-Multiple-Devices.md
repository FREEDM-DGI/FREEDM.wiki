This documentation is mainly for some changes in State Collection to work for multiple devices states request from other module.

## Data Structure in State Collection:
The state of device and channel message will have similar ptree structure.
TakeSnapshot() will be called to obtain the states of various devices through function provided by physical device manager. The state of each device will be added as a sub ptree. 

    ptree sub_ptree;
    sub_ptree.add("type", deviceType);
    sub_ptree.add("signal", signalType);
    sub_ptree.add("value", VALUE);
    m_.m_submessages.add_child("sc.collects.collect", sub_ptree);
    m_curstate = m_.GetSubMessages();

HandleAny() will be called to save any in-transit messages during the state collection cycle. Each in-transit message will be added as a sub ptree.

    ptree sub_ptree;
    sub_ptree.add("type", "Message");
    sub_ptree.add("signal", "inchannel");
    sub_ptree.add("value", intransit);
    m_.m_submessages.add_child("sc.collects.collect", sub_ptree);
    m_curstate = m_.GetSubMessages();

## State Collection Interface:
State Collection is a passive process that won’t be started until it receives a message from other modules. It communicates with other modules through message passing.
The following example illustrates the Load Balance (LB) calling State Collection (SC) for the gateway value, generation value, storage value and messages passing back and forth:

### LB prepares message for requesting gateway, generation and storage:

    CMessage m_sc;
    m_sc.m_submessages.put("sc", "request");
    m_sc.m_submessages.put("sc.source", GetUUID());
    m_sc.m_submessages.put("sc.module", "lb");

    //for multiple devices
    m_sc.m_submessages.put("sc.deviceNum", 3);

    //SST device
    ptree subPtree1;
    subPtree1.add("deviceType", "Sst");
    subPtree1.add("valueType", "gateway");
    m_sc.m_submessages.add_child("sc.devices.device", subPtree1);

    //DRER device
    ptree subPtree2;
    subPtree2.add("deviceType", "Drer");
    subPtree2.add("valueType", "generation");
    m_sc.m_submessages.add_child("sc.devices.device", subPtree2);

    //DESD device
    ptree subPtree3;
    subPtree1.add("deviceType", "Desd");
    subPtree1.add("valueType", "storage");
    m_sc.m_submessages.add_child("sc.devices.device", subPtree3);

### Upon receiving states back in HandleCollectedState():
LB can print out the states based on the type: 

    ptree pt = msg.GetSubMessages();
    if(pt.get_child_optional("CollectedState.gateway"))
    {
        BOOST_FOREACH(ptree::value_type &v, pt.get_child("CollectedState.gateway"))
        {
            Logger.Notice << "SC module returned gateway values: "
                          << v.second.data() << std::endl;
        }
    }
    else if(pt.get_child_optional("CollectedState.geneartion"))
    {
        BOOST_FOREACH(ptree::value_type &v, pt.get_child("CollectedState.generation"))
        {
            Logger.Notice << "SC module returned generation values: "
                          << v.second.data() << std::endl;
        }
    }
    else if(pt.get_child_optional("CollectedState.storage"))
    {
        BOOST_FOREACH(ptree::value_type &v, pt.get_child("CollectedState.storage"))
        {
            Logger.Notice << "SC module returned storage values: "
                          << v.second.data() << std::endl;
        }
    }
    else if(pt.get_child_optional("CollectedState.drain"))
    {
        BOOST_FOREACH(ptree::value_type &v, pt.get_child("CollectedState.drain"))
        {
            Logger.Notice << "SC module returned drain values: "
                          << v.second.data() << std::endl;
        }
    }
    else if(pt.get_child_optional("CollectedState.intransit"))
    {
        BOOST_FOREACH(ptree::value_type &v, pt.get_child("CollectedState.intransit"))
        {
            Logger.Status << "SC module returned intransit messages: "
                          << v.second.data() << std::endl;
        }
    }

## Test Environment Requirement:
Load_Timeout, State_Timeout in LoadBalance.hpp and phase for State Collection in PosixMain.cpp need increasing as the number of device is increasing.

Two devices: 
* Load_Timeout = 400ms
* State_Timeout = 800ms
* SC_timer = 800ms

Three devices:
* Load_Timeout = 400ms
* State_Timeout = 1000ms
* SC_timer = 1000ms