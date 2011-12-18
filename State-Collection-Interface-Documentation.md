State Collection Interface Documentation
State Collection is a passive process, which won’t be started until receiving some special messages from other modules. It communicates with other modules through message passing.
The message should be created with contents of “request”, UUID of the node and module sending the request.
For example, if Load Balancing (lb) module tries to call State Collection (sc) for the gateway value, a message will be prepared like following:
•	freedm::broker::CMessage m_;
•	m_.m_submessages.put("sc", "request");
•	m_.m_submessages.put("sc.source", GetUUID());
•	m_.m_submessages.put("sc.module", "lb");
Upon receiving such message, State Collection will start collecting states (gateway value) from all nodes: a function called StateResponse() will be called with a timer. When the timer expires, a message with collected states will be sent to the requested module.
•	freedm::broker::CMessage m;
•	m_.m_submessages.put(module, "gateway");
•	m_.m_submessages.put("gateway", state_string);
state_string save gateway values separated by comma in a string.



