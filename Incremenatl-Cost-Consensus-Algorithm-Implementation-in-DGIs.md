This page introduces implementation of the Incremental Cost Consensus (ICC) Algorithm within DGIs for the FREEDM project. The ICC is based on paper from Ziang Zhang and Mo-Yuen Chow.

# ICC Implementation Flow Chart
# ICC Implementation Details
ICC is implemented in LoadBalance(LB) module. It adds or updates some functions in LB. A config file named "ICCInit.xml" is under folder config. In this file, two main parts are cost parameters and network topology.

* LB(): Cost parameters (alpah, beta, gama, lambda, epsilon and initial power value) will be obtained from reading file "ICCInit.xml".
* HandlePeerList(): once receiving PeerList from GM, if the number of nodes is larger than 3, network parameters will be obtained from reading file "ICCInit.xml"; follower nodes need to send their initial lambda to others.
* HandleCollectedState(): 