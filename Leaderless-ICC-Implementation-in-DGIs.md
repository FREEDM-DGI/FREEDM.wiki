## Leaderless ICC (LICC) algorithm is based on paper [1]. 
It has some differences from ICC as follows.  
* There is no leader among the nodes. Then there is no total demands available.
* There are three variables need updating: local power mismatch, distributed total power mismatch and local lambda.

## LICC implementation considerations and limitations
It seems that it is much easier in flow chart as comparing with ICC. There are some limitations in this implementation.
* The matrix which describes the network topology need be hard coded in the XML file.
* In one group, the nodes are usually considered fully connected. Then there is unnecessary messages passing if network topology is otherwise.