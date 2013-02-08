This article is a quick how to on configuring timings.

TimingsConfig has been merged into master since this article was written and will be available as part of the 1.3.0 release.

A sample timings file is available in the `config/samples` folder. This timing setup is based on the currently established timings in master. I will make more timings available as I figure them out; they will be available as samples in the configs folder. As part of 1.3 I've made a excel sheet for computing these values available as well.

## Timing Samples

* timings.cfg -- A timing profile we developed to run on our FREEDM Cluster.
* timings-ts7800.cfg -- A timing profile developed for an entirely arm based system. Since the performance of freedm depends on the worst node, this should be appropriate for any configuration using a ARM board.
* timings-mamba.cfg -- (New in 1.3) A timing profile we developed based on the response times we've observed running experiments at FSU. It is slightly slower (??) than timings.cfg

## Timing Settings

A quick reminder about the real-time scheduler. We currently operate a round robin real-time scheduler. I will refer to a modules individual processing time as its "Phase". A round is composed of a GM Phase, an SC Phase and a LB Phase.

**Every DGI instance must have the same timing profile.**

Here is a summary of each parameter and some of my notes about how these values could be derived or related to each other. Note these are suggestions based on my insight into the code base (YMMV)

All times are in milliseconds.

### Group Management Settings

* GM_PHASE_TIME - The time allotted to Group Management as a whole should be greater than max(GM_AYC_RESPONSE_TIMEOUT + GM_PREMERGE_MAX_TIMEOUT + GM_INVITE_RESPONSE_TIMEOUT,GM_AYT_RESPONSE_TIMEOUT)
* GM_FID_TIMEOUT - The time between checks of the FID. I suggest once per round (GM_PHASE_TIME+10), depending on how long the queries take.
* GM_PREMERGE_MIN_TIMEOUT - The minimum amount of time that a node should wait before deciding the node with highest priority has crashed. I recommend 1 Round Trip Time (RTT).
* GM_PREMERGE_GRANULARITY - The step size for the premerge timeout. I recommend 1 RTT.
* GM_PREMERGE_MAX_TIMEOUT - The maximum amount of time that a node should wait before deciding all other nodes with higher priority have crashed. I recommend N (number of nodes) * RTT.
* GM_CHECK_TIMEOUT - How often coordinators should check for other coordinators in the system. I suggest once per round (GM_PHASE_TIME+10)
* GM_AYC_RESPONSE_TIMEOUT - How long nodes have to respond to the coordinator before being removed from the group.
* GM_INVITE_RESPONSE_TIMEOUT - How long nodes have to respond to invitations from a coordinator If you have trouble establishing groups this is a good parameter to adjust.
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
* Group formation is highly dependent on the GM_INVITE_RESPONSE_TIMEOUT parameter. Setting this value too low will not allow for a sufficient amount of time to collect responses from coordinators and invites. If you see a lot of "Unexpected AYC responses" then this parameter should be increased.
* Group stability is dependent on the GM_AYT_RESPONSE_TIMEOUT parameter. If this is set to low the member nodes won't give the coordinator enough time to respond to all their requests, and will leave the group. If you see the group membership changing frequently, or the group id constantly changing, try increasing this parameter.
* There is no hard boundary between modules. If your groups are stable, but state collections are not finishing, then consider reducing the number of LB migrations per phase or increasing state collection's time.
* Watch the output of the Broker module. It can report how long it is scheduling modules for. If you frequently see modules being schedule for less than their phase time then you should increase the time for other modules; they are plundering another module's time.

## Using The Excel Sheet And Understanding The Timings

As part of 1.3 we have made an excel sheet available which can be used to compute the timing for various modules. There are three parameters which dictate how the sheet produces values. One (TProc) is computed using experimental data and the others (Nodes and TPTM) are adjustable by the user.

### Using The Sheet

To generate a set of timing parameters one must first collect the requisite data. Here are the parameters that must be collected and the techniques that can be used to find them. THE SHEET IS IN SECONDS.

* TPTM -- Collect this value by performing a ping, preferably with packets of at least the maximum size you intend to send. For 1.3, messages tend to stay at less than 1 MTU so approximately 1400 bytes is sufficient. This value is typically small, but OPNET or other network simulators can drive this value up significantly. Found as named cell TPTM, located at H1

* Nodes -- This cell should be the maximum number of nodes you intend to run simultaneously. Located at R2 (Not named)

* TProc -- TProc is actually computed using data collected in a run of the system. To capture the requisite data, run a small slice of the system with ONLY two (More nodes will mislead the calculations because of how the processing queue works) nodes and capture a log with the Group Management log level set to 6. From there, grep out the lines containing the phrase "after query sent" and copy the timings from these lines into the excel sheet. There's an example of what you are looking for below. These values can go directly into the A column (it doesn't matter if they are AYC or AYT; the formula is the same). The B column computes TProc. In The H column there are some statistics about the data collected, specifically, how the values are divided into quartiles. 

```
    AYC response received 00:00:00.038365 after query sent
    AYT response received 00:00:00.054224 after query sent
    AYT response received 00:00:00.055469 after query sent
    AYT response received 00:00:00.056330 after query sent
    AYT response received 00:00:00.056489 after query sent
    AYT response received 00:00:00.056032 after query sent
    AYT response received 00:00:00.055191 after query sent
    AYT response received 00:00:00.055169 after query sent
```

The large block shows all the timings you can produce, given that you want to accept all messages that arrive within a specific quartile. For example, selecting 4, you would be able to accept all messages since to that node since Q4 is the maximum of all the values collected. Three is the upper quartile and so on.

Do yourself a favor and round them up a little when entering them into your timing.cfg