Here's a checklist for creating a module:

1. Create the source files
2. Implement your handlers and methods
3. Hook the new module into the execution cycle.
4. Add your new implementation files to Broker/src/CMakeLists.txt

## Template

Here is a sample for creating a module with some examples to help get started. A module can interact with other modules (such as GroupManagement and StateCollection) via DGI's Message Passing Interface:

Here is a sample header.

    #ifndef YOURAGENT_HPP
    #define YOURAGENT_HPP

    #include "CMessage.hpp"
    #include "IAgent.hpp"
    #include "IHandler.hpp"
    #include "IPeerNode.hpp"

    #include <boost/shared_ptr.hpp>

    namespace boost {
    namespace system {

    class error_code;

    }
    }

    namespace freedm {
    namespace broker {
    namespace ym {

    class YourAgent
      : public IReadHandler, public IPeerNode,
        public IAgent< boost::shared_ptr<IPeerNode> >
    {
    public:
        /// Constructor
        YourAgent(std::string uuid);

        /// Called to start the module
        void Run();

    private:
        /// Handles recieving peer lists; recommended
        void HandlePeerList(MessagePtr msg, PeerNodePtr peer);

        /// You want one handler for each type of message you expect to receive
        void HandleSomeType(MessagePtr msg, PeerNodePtr peer);

        /// Default handler for messages with no handler
        void HandleAny(MessagePtr msg, PeerNodePtr peer);

        /// An example of how to use timers; called when our timer expires
        void OnTimerExpired(const boost::system::error_code& ec);

        /// A timer, to run a function at some point in the future
        CBroker::TimerHandle m_timer;

        /// Set containing all peer DGI
        PeerSet m_peers;
    };

    } // namespace gm
    } // namespace broker
    } // namespace freedm

    #endif

Here are the highlights:
* **The Run Function:** The start point for your module. It should take no arguments because it is inserted as a scheduled task, which takes no arguments by definition. Any arguments that your object needs should be passed in by the constructor
* **Message Handlers:** The functions which handle incoming message. Each expected message type should have its own handling function. There is an additional, recommended handler, "any," which is to handle any message not processed by the other handlers
* **Timer Handle:** (Optional) if you need to run some task(s) periodically, you'll need a timer. This is an example timer handle. You'll need to request the Broker to allocate you one (See the constructor implementation).

And here's a .cpp

    #include "YourModule.hpp"

    #include "CBroker.hpp"
    #include "CLogger.hpp"
    #include "CMessage.hpp"
    #include "gm/GroupManagement.hpp"

    #include <iostream>
    #include <stdexcept>

    #include <boost/asio.hpp>
    #include <boost/bind.hpp>
    #include <boost/date_time/posix_time/posix_time.hpp>
    #include <boost/property_tree/ptree.hpp>
    #include <boost/system/error_code.hpp>
    #include <boost/system/system_error.hpp>

    namespace freedm {
    namespace broker {
    namespace ym {

    namespace {

    /// This file's logger.
    CLocalLogger Logger(__FILE__);

    }

    ///////////////////////////////////////////////////////////////////////////////
    /// Creates a new YourAgent
    ///
    /// @param uuid the unique identifier of this DGI
    ///////////////////////////////////////////////////////////////////////////////
    YourAgent::YourAgent(std::string uuid)
        : IPeerNode(uuid)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;

        /* When requesting a timer from the Broker, it is ours forever, so 
           we store it in a member variable. Be careful not to leak these. */
        m_timer = CBroker::Instance().AllocateTimer("ym");

        /* Processes messages addressed to any (these are sent to every module) of
           type PeerList. */
        RegisterSubhandle("any.PeerList", boost::bind(&YourAgent::HandlePeerList,
                                                      this, _1, _2));

        /* Process messages addressed to ym (us) of type SomeType. */
        RegisterSubhandle("ym.SomeType", boost::bind(&YourAgent::HandleSomeType,
                                                     this, _1, _2));

        /* any with no message type matches every message. This must be registered
           last, since handlers registered later will match no messages. */
        RegisterSubhandle("any", boost::bind(&YourAgent::HandleAny, this, _1, _2));
    }

    ///////////////////////////////////////////////////////////////////////////////
    /// Runs the module. This function is called the first time the module starts
    /// because we schedule it using CBroker.Schedule() in main(). It is called
    /// again in the future because it schedules itself.
    ///
    /// The only real work we do here is to send a message to ourself.
    ///////////////////////////////////////////////////////////////////////////////
    void YourAgent::Run()
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;

        CMessage msg;

        /* The address we want to send the message to on some unknown DGI.
           We specify which DGI will receive the message below. */
        msg.SetHandler("ym.SomeType");

        /* A message can have any number of submessages. Here we add a submessage
           named data. The content of the submessage is 42. */
        msg.m_submessages.put("data", "42");

        /* We use PeerNode::Send() to send a message to a peer. Confusingly, we
           also inherit from PeerNode, so this call sends it to ourself. */
        Send(msg);

        /* Schedule ourself so that we run again. This will occur almost
           immediately, unless we have passed the end of our phase, in which case
           it will happen at the start of our next phase. */
        CBroker::Instance().Schedule("ym",
                                     boost::bind(&YourAgent::Run, this),
                                     false);
    }

    ///////////////////////////////////////////////////////////////////////////////
    /// Receives an updated list of peers that we are connected to.
    ///
    /// @param msg the message containing the list of peers
    /// @param peer the DGI that sent the message, should be the leader of our
    ///             group
    ///////////////////////////////////////////////////////////////////////////////
    void YourAgent::HandlePeerList(MessagePtr msg, PeerNodePtr /*peer*/)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;

        /* In this example, we don't do anything with this list of peers,
           but it's usually pretty important to know who's in your group. */
        m_peers = gm::GMAgent::ProcessPeerList(msg);
    }

    ///////////////////////////////////////////////////////////////////////////////
    /// Receives and processes a SomeType message.
    ///
    /// @param msg the message containing the list of peers
    /// @param peer the DGI that sent the message; in this example, that's ourself
    ///////////////////////////////////////////////////////////////////////////////
    void YourAgent::HandleSomeType(MessagePtr msg, PeerNodePtr peer)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;

        Logger.Notice << "Received SomeType message from "
                      << peer->GetUUID() << ": " 
                      << msg->GetSubMessages().get<std::string>("data")
                      << std::endl;

        /* Schedule a function to be called in the future. If this time is past the
           end of our phase, or is not_a_date_time, then the function will be called
           during our next phase. */
        CBroker::Instance().Schedule(m_timer,
                                     boost::posix_time::seconds(1),
                                     boost::bind(&YourAgent::OnTimerExpired,
                                                 this,
                                                 boost::asio::placeholders::error));
    }

    ///////////////////////////////////////////////////////////////////////////////
    /// Receives all messages not processed by any other handler.
    ///
    /// @param msg the message
    /// @param peer the DGI that sent the message, either ourself or a remote peer
    ///////////////////////////////////////////////////////////////////////////////
    void YourAgent::HandleAny(MessagePtr msg, PeerNodePtr /*peer*/)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;

        if (msg->GetHandler().find("ym") == 0)
        {
            throw std::runtime_error("Unhandled Your Module Message");
        }

        /* Here we receive and ignore messages addressed to "any," with the
           exception of PeerList messages, which we registered to receive in
           HandlePeerList() instead. */
    }

    ///////////////////////////////////////////////////////////////////////////////
    /// Scheduled to run in the future by HandleSomeType()
    ///
    /// @param ec used to indicate an asynchronous error has occurred
    ///////////////////////////////////////////////////////////////////////////////
    void YourAgent::OnTimerExpired(const boost::system::error_code& ec)
    {
        Logger.Trace << __PRETTY_FUNCTION__ << std::endl;

        if (ec && ec != boost::asio::error::operation_aborted)
        {
            throw boost::system::system_error(ec);
        }

        Logger.Notice << "Received a message some time ago" << std::endl;
    }

    } // namespace ym
    } // namespace broker
    } // namespace freedm

**Note that `CBroker::Instance()` was added after the DGI 1.5 release.** If you are working with 1.5 or earlier, you will need to pass a reference to the broker in the constructor and store the reference as a member variable.

Similarly, **`GMAgent::ProcessPeerList()` requires a second argument in DGI 1.5 and earlier.** For the additional argument, just pass `GetConnectionManager()`.

## Module Components

### Timers
Timers are objects which set a minimum "deadline" for a function to be executed. A timer specifies some interval after which the specified function will be called. The term minimum is used because a timer may expire during another modules phase and will placed into a ready queue until the module has regained control of the worker.

Real-Time timers are an abstraction of Boost timers, and are allocated using the `TimerHandle` type. Timers can be allocated by requesting an allocation from the broker:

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

    gm::GMAgent GM(id);
    sc::SCAgent SC(id);
    lb::LBAgent LB(id);

Add your own:

    ym::YourAgent YM(id);

Look for the block where the other modules are registered. Here is a sample of registering a module

    CBroker::Instance().RegisterModule("ym",boost::posix_time::seconds(3));
    CDispatcher::Instance().RegisterReadHandler("ym", "ym", &YM)

The first line registers the module with the scheduler. The first parameter is a short string that is used to name the owner of the queues and timers the broker creates. The second is the amount of time that the module is given to execute. The execution time should be sufficient for your module to execute the entirety of its periodic task. (Note that it would be better to use the existing timings interface so that the timing is configurable, see [[Timer Settings in the Real Time Code]]

The second line registers the module with the Dispatcher. The first parameter is a string that identifies the module that will receive the messages that the dispatcher delivers. It should be the same as the name given as the first parameter of the first line.  The second parameter specifies the token that the module will ask for (as part of CMessage.SetHandler), typically this should be the same as the first argument. The string "any" will deliver EVERY message received by the DGI to the given module. The third argument is the instance of your module that you created earlier.