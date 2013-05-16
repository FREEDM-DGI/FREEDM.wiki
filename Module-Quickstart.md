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
        void HandlePeerList(MessagePtr msg,PeerNodePtr peer);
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