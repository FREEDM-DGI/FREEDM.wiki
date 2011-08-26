I've written a couple of new classes to reduce the amount of repeated code in the FREEDM codebase. They are IPeerNode and IAgent. IPeerNode is meant to be used as a base for the specific types of PeerNode used by your module. IAgent provides functions and typedefs that help make the module code more consistent. I will outline both and using them later.

I've changed group management to use a map keyed on uuid for the peer set. Using set didn't guarantee uniqueness of uuid's in the container, using a map will. The IAgent class provides some utility functions for making working with these containers easier.

## About IPeerNode

The IPeerNode provides an interface for generically describing a PeerNode. It is intended to provide a base class common to all the modules in FREEDM. In addition to storing the status of a node, it also now provides a method for sending a message to a node. I have provided both a Send and AsyncSend function. AsyncSend schedules the send operation with the io_service and should probably be your go to as far as your send operations go.

To use the IPeerNode, you should define a PeerNode class specific to your module by inheriting from it. In for group management I created gm/GMPeerNode.hpp. Since all of the PeerNodes seems to have some pretty basic functionality, you simply need to inherit from IPeerNode and define your status codes as something that can be stored as an int (an Enumeration or integer). Also note that this more powerful peer node needs more information to be constructed, specifically the io_service, the dispatcher, and connection manager.

## About IAgent

IAgent is a templated class. IAgent is templated on the peernode type. It provides 4 utility functions for working with peer sets.  In addition it includes 3 typedefs that allows code to be very consistent. PeerSet, PeerNodePtr, and PeerSetIterator. When your agent inherits from IAgent, you will have access to those types. You can see gm/GroupManagement.hpp for an example of the inheritance you should use.

All of your code should still work as it did before, but I highly recommend we continue moving towards a clean and consistent code base. Please consider refactoring your modules for your next development goal.
