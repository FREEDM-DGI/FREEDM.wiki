This article is a quick how to on configuring timings.

A snapshot of the in development TimingsConfig branch that this article is written about is available as tag [1.2.0-Timings1](https://github.com/scj7t4/FREEDM/archive/1.2.0-Timings1.zip) (Download Link).

This particular snapshot includes the new changes to the device adapters. Upgrading from release 1.2.0 requires additional configuration changes (See [[Writing the adapter specification]]; This replaces fpga.xml)

A sample timings file is available in the `config/samples` folder. This timing setup is based on the currently established timings in master. I will make more timings available as I figure them out; they will be posted as download links in this article. A timing profile should be `config/timings.cfg`

### Timing Samples
* [TS-7800](https://raw.github.com/scj7t4/FREEDM/TimingsConfig/Broker/config/samples/timings-ts7800.cfg) - A config that works with one TS-7800 forming five node groups.

## Timing Settings

A quick reminder about the real-time scheduler. We currently operate a round robin real-time scheduler. I will refer to a modules individual processing time as its "Phase". A round is composed of a GM Phase, an SC Phase and a LB Phase.

Note also that round trip time includes not only UDP transmission, but also the processing of the message by the DGI. I have observed that unpacking the XML format used by the messaging module takes at least 25 ms on the TS-7800.

**Every DGI instance must have the same timing profile.**

Here is a summary of each parameter and some of my notes about how these values could be derived or related to each other. Note these are suggestions based on my insight into the code base (YMMV)

All times are in milliseconds.

### Group Management Settings

* GM_PHASE_TIME - The time allotted to Group Management as a whole should be greater than max(2*GM_RESPONSE_TIMEOUT + GM_PREMERGE_MAX_TIMEOUT,GM_AYT_RESPONSE_TIMEOUT)
* GM_FID_TIMEOUT - The time between checks of the FID. I suggest once per round (GM_PHASE_TIME+10), depending on how long the queries take.
* GM_PREMERGE_MIN_TIMEOUT - The minimum amount of time that a node should wait before deciding the node with highest priority has crashed. I recommend 1 Round Trip Time (RTT).
* GM_PREMERGE_GRANULARITY - The step size for the premerge timeout. I recommend 1 RTT.
* GM_PREMERGE_MAX_TIMEOUT - The maximum amount of time that a node should wait before deciding all other nodes with higher priority have crashed. I recommend N (number of nodes) * RTT.
* GM_CHECK_TIMEOUT - How often coordinators should check for other coordinators in the system. I suggest once per round (GM_PHASE_TIME+10)
* GM_RESPONSE_TIMEOUT - How long nodes have to respond to invitations from a coordinator If you have trouble establishing groups this is a good parameter to adjust.
* GM_AYT_RESPONSE_TIMEOUT - How long the coordinator has to respond to keep alive messages from the member nodes. If groups break often, try increasing this parameter.
* GM_TIMEOUT_TIMEOUT - How long between checks by the group members to see if their coordinator is still alive. I suggest once per round.

### Load Balancing Settings
* LB_PHASE_TIME - Length of the LB phase. Recommended to be set to (LB_GLOBAL_TIMER * Desired number of migrations). It is also recommended to keep the number of migrations per phase to be low.
* LB_GLOBAL_TIMER - Length of time in between individual migrations. Should be set to be longer than the time required to do an individual migration.
* LB_STATE_TIMER - How often the state is collected. Should be set to a value greater than LB_PHASE_TIME

### State Collection Settings
* SC_PHASE_TIME - The amount of time needed for state collection to run. It should be set to a value large enough that the state can be collected each time.

### Communication Protocols
* CSRC_RESEND_TIME - The amount of time that the send and wait protocol should wait before considering a packet lost (No ACK). Should be greater than 1 RTT. If this is set too low it will appear that devices are not receiving messages.
* CSRC_DEFAULT_TIMEOUT - The time that a message should be considered to be worth sending if the module does not specify a TTL.
* CSUC_RESEND_TIME - See CSRC_RESEND_TIME.

### Clock Synchronization
* CS_EXCHANGE_TIME - Time duration between clock message exchanges; how often the system should try to synchronize the clocks. Setting this too low can be counter productive.

## Some More Tips For Working Out Timings

* Setting the CSRC_RESEND_TIME too low can make it look like all the modules are broken, when in fact, the receiver is being flooded by resent messages. A good diagnostic is to squelch all output except GM's and watch for the AYC queries and replies to be passed back and forth.
* Group formation is highly dependent on the GM_RESPONSE_TIMEOUT parameter. Setting this value too low will not allow for a sufficient amount of time to collect responses from coordinators and invites. If you see a lot of "Unexpected AYC responses" then this parameter should be increased.
* Group stability is dependent on the GM_AYT_RESPONSE_TIMEOUT parameter. If this is set to low the member nodes won't give the coordinator enough time to respond to all their requests, and will leave the group. If you see the group membership changing frequently, or the group id constantly changing, try increasing this parameter.
* There is no hard boundary between modules. If your groups are stable, but state collections are not finishing, then consider reducing the number of LB migrations per phase or increasing state collection's time.
* Watch the output of the Broker module. It can report how long it is scheduling modules for. If you frequently see modules being schedule for less than their phase time then you should increase the time for other modules; they are plundering another module's time.