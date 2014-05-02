# Basic Scenario: 
Two nodes do power migrations. Node with excess generating capacity transfer power to node that have excess load. The communications between two nodes involve messages passing back and forth. Each message can be regarded as one quantum of power δ. If a number of messages K have been sent but not received, the imbalanced power will be δK. This imbalance will tend to make the physical system unstable.

# DGI Configuration for Invariant Check Code
In config/freedm.cfg, there is an option named check-lb-invariants = 1. It is omitted by default, which means check invariant code won't work. If it is set, invariant code will work. Unfortunately, this will prevent less power migration in Load Balance currently. This issue is still in investigation. 

# Physical Invariant:
The invariant of physical system (7 SST nodes) has been defined as the following formula:

{(ω-ω_0 )^2 (Dω+m)+(ω-ω_0 )(kP^2 )>δK(ω-ω_0)}

The parameters are:

* 1) ω is the frequency of the physical system 
* 2) ω_0=376.80 
* 3) D=0.08
* 4) m=0.01
* 5) k=5.001e-8
* 6) K= imbalanced power
* 7) P=1000*K (since all the power is concentrated on a single SST for simulation simplicity)
* 8) δ=1

The frequency will be considered as a device to DGI. In DGI, two files under config folder has to be updated: adapter.xml and device.xml. If no device has been added into those two files, the physical invariant won’t make any effects.


# Diagram illustration:
The following diagram shows how to generate the imbalance power using DGI, simulation server and PSCAD.
 
![Cyber Physical Invariant Check System Configuration](http://imgur.com/Hriobmc.jpg)

* DGI 2 has been set power = 138 in fake adapter. 
* DGI 1 will communicate with PSCAD and be initialized to 0 in PSCAD.

When DGI 1 and DGI 2 form a group, they will do the power migration and try to reach the average Normal value = 138/2=69. Because the communication between DGI 2 and PSCAD has been cut off, there will be an increasing power for DGI 1 in PSCAD as the power migration happens. This increased power will be the imbalanced power for the physical system.

P.S. The unit migration step has been set to 3 in order to converge faster.

# Results:
The following diagram shows DGI with the invariant code will stop power migration when K = 60. It means that the physical invariant won’t be satisfied after K = 60.

![Cyber Physical Invariant Check Code Stop Power Migration at K = 60](http://imgur.com/XacNwaT.jpg)

In contrast with the DGI without the invariant code, the following diagram shows that power migration won’t stop until K reaches the Normal = 69.

![Power Migration Lead to K = 69](http://imgur.com/DT1Btbh.jpg)