The group state is now available by reading a device on the FREEDM system. The value of device is updated each time the check or timeout procedure is called, that is, once at the beginning of the Group Management phase.

Data is stored in the device as a bit field. Because of the way data is passed to and from the RTDS and PSCAD the data is transported as a float, although the individual bits are unaffected by this process, it may be necessary to convert the float to an unsigned integer to be able to preform the bit fiddling needed to access the information.

## Important Assumptions

This setup assumes that all nodes are aware of all other nodes in the system and that all the Group Management status tables are the same. That is, there is not a random UUID some node is aware of that some other node isn't aware of. This is reasonable because of the experiments we are currently running, and the fact that the container for the other nodes in the system is a map so when iterated the items are returned in alpha numeric order.

**_UUIDS ARE ENTERED IN THE BITFIELD IN ASCENDING ALPHANUMERIC ORDER._**

## Bit Field Structure

Note that 2^0 is set based on the endianess of an x86_64 machine.

1. (2^0) - Set to 1 if the node editing the device is the coordinator.

1. (2^1) - Set to 1 if the node with the first UUID is in the same group as the node editing the bitfield

1. (2^2) - Set to 1 if the node with the second UUID is in the same group as the node editing the bitfield.

1. (2^n) - Set to 1 if the node with the nth UUID is in the same group as the node editing the bitfield.

Bits of non-members will be set to 0. The node will always set the bit relating to its own UUID to 1.
