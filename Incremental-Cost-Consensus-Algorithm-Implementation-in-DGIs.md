This page introduces implementation of the Incremental Cost Consensus (ICC) Algorithm within DGIs for the FREEDM project. The ICC is based on paper [1] and implemented on PlugNPlay branch.

## ICC Implementation Flow Chart
![ICC Implementation in LoadBalancing](http://i.imgur.com/zYkYJhe.jpg?1)
## ICC Implementation Details
ICC is implemented in LoadBalance(LB) module. It adds or updates some functions in LB. A config file named "ICCInit.xml" is under folder config.  

### ICCInit.xml
In this file, two main parts are cost parameters and network topology.
* Cost parameters include alpah, beta, gama, lambda, epsilon and initial power value.
* Network Topology contains row-stochastic matrix information for lambda update. 

### Updating Exist Functions
* LB(): Cost parameters will be obtained from reading file "ICCInit.xml".
* HandlePeerList(): Once receiving PeerList from GM, if the number of nodes is larger than 3, network parameters will be obtained from reading file "ICCInit.xml"; follower nodes need to send their initial lambda to others.
* HandleCollectedState(): The leader could collect total demands after state collection return collected states. Then leader could call LeaderICC() to update its lambda if it has already received all lambdas from other followers.

### Creating New Functions
* LeaderICC(): The leader updates its lambda based on equation 12 and calculate its power generation. Then it calls Update().
* FollowerICC(): The follower updates its lambda based on equation 10 and calculate its power generation. Then it calls Update().
* Update(): The node send out its lambda and generation power to the leader or other nodes.

### Creating New Message Handlers
* HandleLamda(): The leader obtains and saves lamdas from other followers.
* HandleUpdate(): Based on received lambda and power generation, the nodes call LeaderICC() or FollowerICC().
Those two message handlers should be registered before "any" handler in LB module.

## Results
### Test1: Three-unit system in case study 1 from [1]
![Three Nodes Fully Connection](http://i.imgur.com/tgaNWhY.jpg)
* For the leader, it will receive lambda and power generation (packed in one message)from the other two followers.
* For the follower, it will receive lambda from the leader and another follower.

If the node update lambda N times to reach its converge value, then the messages for each node is 2 times N.

The test scenarios contain fixed demand converge and step load converge. The step load converge is implemented through PlugNPlay device controller.

### Test2: Five-unit system in case study 2 from [1]
![Five Nodes Star Connection](http://i.imgur.com/oH6zwQh.jpg)
* For the leader, it will receive lambda and Power generation from other four followers.
* For the follower, it will only receive lambda from the leader.

If the node update lambda N times to reach its converge value, then the messages for the leader are 4 times N, for the follower are N.

Currently, since DGIs in the FREEDM are fully connected, a hard-coded network matrix in ICCInit.xml is applied to deal with received lambda and power generation. Thus, the follower will still receive lambda from other followers but it will discard those messages.


## Reference:
[1] Ziang Zhang, Mo-Yuan Chow. Incremental Cost Consensus Algorithm in a Smart Grid Environment.