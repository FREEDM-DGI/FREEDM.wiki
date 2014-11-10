## Protocol Buffer Basics
### Protocol buffers provides a flexible, efficient, automated mechanism for serializing and retrieving structured data. The developer could define how the data could be structured in .proto files. Then the protocol buffer compiler is run to generate data access classes. Those classes could be used in the application to populate, serialize, and retrieve messages.

### State Collection has a protocol buffers named StateCollection.proto [here](https://github.com/FREEDM-DGI/FREEDM/blob/master/Broker/src/messages/StateCollection.proto) 
* MarkerMessage
* DeviceSingalStateMessage
* StateMessage
* DeviceSingalRequestMessage
* RequestMessage
* CollectedStateMessage
* StateCollectionMessage

## State Collection Functions
### HandleIncomingMessage 