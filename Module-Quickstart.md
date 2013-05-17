Here's a checklist for creating a module

1. Create the source files
2. Implement your handlers and methods
3. Hook the new module into the execution cycle.

##Template

Here is a sample for creating a module with some examples to help get started. A module can interact with other modules (such as GroupManagement and StateCollection via DGI's Message Passing Interface):

Here is a sample header.

    #ifndef YOURAGENT_HPP_
    #define YOURAGENT_HPP_

    #include "CConnection.hpp"
    #include "CConnectionManager.hpp"
    #include "CDispatcher.hpp"
    #include "CGlobalPeerList.hpp"
    #include "CMessage.hpp"
    #include "IAgent.hpp"
    #include "IHandler.hpp"
    #include "IPeerNode.hpp"

    #include <boost/progress.hpp>
    #include <boost/property_tree/ptree.hpp>
    #include <boost/shared_ptr.hpp>

    using boost::property_tree::ptree;

    using namespace boost::asio;

    namespace freedm {

    namespace broker {

    namespace your {

    /// Declaration of Garcia-Molina Invitation Leader Election algorithm.
    class YourAgent
      : public IReadHandler, public IPeerNode,
        public IAgent< boost::shared_ptr<IPeerNode> >
    {
      public:
        /// Constructor for using this object as a module.
        YourAgent(std::string uuid_, CBroker &broker);
        /// Module destructor
        ~YourAgent();
    
        /// Default handler for messages with no handler
        void HandleAny(MessagePtr msg,PeerNodePtr peer);
        /// Handles recieving peerlists; recommended
        void HandlePeerList(MessagePtr msg,PeerNodePtr peer);
        /// Handles recieving a message of type "SomeType"; one for each type of message you expect recieve
        void HandleSomeType(MessagePtr msg,PeerNodePtr peer);
        /// Called to start the system
        int	Run();
      protected:
        ///A Timer handle (Example)
        CBroker::TimerHandle m_timer;
        ///The broker!
        CBroker& m_broker;
    };

    } // namespace gm

    } // namespace broker

    } // namespace freedm

    #endif

Here are the highlights:
* **The Run Function:** The start point for your module. It should take no arguments because it is inserted as a scheduled task, which takes no arguments by definition. Any arguments that your object needs should be passed in by the constructor
* **Message Handlers:** The functions which handle incoming message. Each expected message type should have its own handling function. There is an additional, recommended handler, "Any" which is to handle any message not processed by the other handlers
* **Timer Handle:** (Optional) if you need to run some task(s) periodically, you'll need a timer. This is an example timer handle. You'll need to request the Broker to allocate you one (See the constructor implementation).
* **Reference to the Broker**: It is handy to have and stuff.

And here's a .cpp

    #include "YourModule.hpp"

    #include "CBroker.hpp"
    #include "CConnection.hpp"
    #include "CLogger.hpp"
    #include "CMessage.hpp"
    #include "SRemoteHost.hpp"
    #include "CDeviceManager.hpp"
    #include "PhysicalDeviceTypes.hpp"
    #include "CTimings.hpp"

    #include <algorithm>
    #include <cassert>
    #include <cstdlib>
    #include <exception>
    #include <fstream>
    #include <iomanip>
    #include <iostream>
    #include <string>
    #include <vector>
    #include <stack>

    #include <boost/asio.hpp>
    #include <boost/assign/list_of.hpp>
    #include <boost/bind.hpp>
    #include <boost/date_time/posix_time/posix_time.hpp>
    #include <boost/date_time/posix_time/posix_time_types.hpp>
    #include <boost/foreach.hpp>
    #include <boost/function.hpp>
    #include <boost/functional/hash.hpp>
    #include <boost/property_tree/ptree.hpp>
    #include <boost/range/adaptor/map.hpp>
    #include <boost/serialization/string.hpp>
    #include <boost/serialization/vector.hpp>
    #include <boost/serialization/shared_ptr.hpp>

    using boost::property_tree::ptree;

    namespace freedm {

    namespace broker {

    namespace your {

    namespace {

    /// This file's logger.
    CLocalLogger Logger(__FILE__);

    }
    YourAgent::YourAgent(std::string p_uuid, CBroker &broker)
        : IPeerNode(p_uuid,broker.GetConnectionManager()),
        m_broker(broker)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;
        AddPeer(GetUUID());
        m_timer = broker.AllocateTimer("yourmodule");
     
        PrehandleFunctor f = boost::bind(&YourAgent::Prehandler, this, _1, _2, _3);    
        RegisterSubhandle("any.PeerList", boost::bind(&YourAgent::HandlePeerList, this, _1, _2));
        RegisterSubhandle("yourmodule.SomeType", boost::bind(&YourAgent::SomeType, this, _1, _2));
        RegisterSubhandle("any", boost::bind(&YourAgent::HandleAny, this, _1, _2));
    }
    
    #pragma GCC diagnostic ignored "-Wunused-parameter"
    void YourAgent::HandleAny(MessagePtr msg, PeerNodePtr peer)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;
        if(msg->GetHandler().find("yourmodule") == 0)
        {
            Logger.Error<<"Unhandled Your Module Message"<<std::endl;
            msg->Save(Logger.Error);
            Logger.Error<<std::endl;
            throw std::runtime_error("Unhandled Your Module Message");
        }
    }
    #pragma GCC diagnostic warning "-Wunused-parameter"
    
    void YourAgent::HandlePeerList(MessagePtr msg, PeerNodePtr peer)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;
       m_UpNodes = ProcessPeerList(msg,GetConnectionManager());
    }
    
    void YourAgent::HandleSomeType(MessagePtr msg, PeerNodePtr peer)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;
        ptree &pt = msg->GetSubMessages();
    }
    
    int YourAgent::Run()
    {
        return 0;
        return CGlobalPeerList::instance().GetPeer(uuid);
    }

    } // namespace

    } // namespace broker

    } // namespace freedm

## Module Components

### Timers
Timers are objects which set a minimum "deadline" for a function to be executed. A timer specifies some interval after which the specified function will be called. The term minimum is used because a timer may expire during another modules phase and will placed into a ready queue until the module has regained control of the worker.

Real-Time timers are an abstraction of boost timers, and are allocated using the `TimerHandle` type. Timers can be allocated by requesting an allocation from the broker:

    TimerHandle m_timer = broker.AllocateTimer("yourmodule");

Timers are set by providing a boost::posix_time::time_duration and a functor to execute (typically via boost ::bind).

     m_broker.Schedule(m_timer, boost::posix_time::milliseconds(600), 
        boost::bind(&YourModule::Method, this, boost::asio::placeholders::error));

Note that the resolved function are the same as for boost's normal implementation of timers: The function that is referenced by the functor takes only one argument which is of type boost::system::error_code. That is they must have a signature of the form:

    YourModule::Method( const boost::system::error_code& err)

Timers can also take a special timing value: boost::posix_time::not_a_date_time for the expiration time. That timer will expire immediately after the module loses control of execution (For it to run the next time the phase is available)

TimerHandles only need to be allocated once, and it is recommended to do so in the constructor, although they can be created at any time.

### Message Handlers

Message handlers select message subtypes for processing. All messages contain a special key that indicates which handler should process a message. (See Messages) A message handler should have a function signature:

    void YourModule::HandleSomeType(MessagePtr msg, PeerNodePtr peer)

msg is a pointer to a CMessage that contains the data payload sent by some DGI process indicated by peer.

We recommend creating a handler for each message type you expect to receive, and a wildcard handler to handle any messages that are not specifically named.

Message handlers are registered with the module in the constructor.

    RegisterSubhandle("Sometype",boost::bind(&YourModule::HandleSomeType, this, _1, _2));
    RegisterSubhandle("any",boost::bind(&YourModule::HandleAny, this, _1, _2));

The special keyword "any" will match any message. Handlers are tried in the order they are registered with the module. Any should be the last module specified.

### Peers and Peersets

The DGI provides a object for interacting with peers: the PeerNode object. Typically you are provided with a PeerNodePtr, a pointer to a peer object. A PeerNodePtr is a construct to facilitate interacting with other nodes. A PeerNode provides GetUUID() and Send() methods which are used to get the UUID and to send messages to a node.

PeerSets are containers which store a number of PeerNodePtrs. The IAgent class provides several functions for manipulating PeerSets.

GroupManagement provides a static function for processing the "any.PeerList" message it sends when the group status changes. This function, GMAgent::ProcessPeerList takes in a message and a connection manager (Available by the GetConnectionManager() method provided via the PeerNode class your module inherits from) and returns a PeerSet.

### Messages

Messages are stored using the CMessage type. CMessages provide various functionality to deliver the contents of messages to remote nodes.

#### Creating Messages

Data is transported in messages using the boost::property_tree container, which allows for a complex key-value structure. Here is an example of creating a message:

    CMessage m_;
    m_.SetHandler("gm.Invite");
    m_.m_submessages.put("gm.source", m_GroupLeader);
    m_.m_submessages.put("gm.groupid",m_GroupID);
    m_.m_submessages.put("gm.groupleader",m_GroupLeader);
    m_.m_submessages.put("gm.groupleaderhost",p->GetHostname());
    m_.m_submessages.put("gm.groupleaderport",p->GetPort());

m_submessages is a public member of the CMessage (The property tree) please refer to the documentation for boost property trees for information on manipulating the tree. Note that you must call SetHandler to specify what should process the message (Module, then message type)

#### Reading Messages

As before, read the boost documentation on manipulating property trees for further documentation on manipulating them.

Here is an example of accessing values from a CMessage:

    ptree &pt = msg->GetSubMessages();
    unsigned int GroupID = pt.get<unsigned int>("gm.groupid");
    unsigned int m_GroupLeader = pt.get<std::string>("gm.groupleader");

We get the property_tree by reference because it is faster than making a copy of the entire structure.

## Registering Your Module

Modules are registered in PosixMain.cpp. First, in PosixMain, make an instance of your class. Find the others:

    gm::GMAgent GM(id, broker);
    sc::SCAgent SC(id, broker);
    lb::LBAgent LB(id, broker);

Add your own:

    ym::YourModule YM(id,broker);

Look for the block where the other modules are registered. Here is a sample of registering a module

    broker.RegisterModule("ym",boost::posix_time::milliseconds(EXECUTIONTIME);
    dispatch.RegisterReadHandler("ym", "ym", &YM);

The first line registers the module with the scheduler. The first parameter is a short string that is used to name the owner of the queues and timers the broker creates. The second is the amount of time that the module is given to execute. The execution time should be sufficient for your module to execute the entirety of its periodic task.

The second line registers the module with the Dispatcher. The first parameter is a string that identifies the module that will receive the messages that the dispatcher delivers. It should be the same as the name given as the first parameter of the first line.  The second parameter specifies the token that the module will ask for (as part of CMessage.SetHandler), typically this should be the same as the first argument. The string "any" will deliver EVERY message received by the DGI to the given module. The third argument is the instance of your module that you created earlier.
