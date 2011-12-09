## System Requirements

In order to use the DGI software, you must have n computers (where n is the number of DGI instances you want to run) each with the following:

* GCC compiler
* Boost 1.46 or Greater

The lineclient and PSCAD software requires:

* GCC Compiler
* Boost 1.44 or Greater
* PSCAD Professional 4X

The launching utility which spawns a line client and the DGI instances requires a machine that has:

* Python 2.7
* Fabric 1.3.1 or greater
* SSH access to all involved machines

## Compiling Boost / Installing Boost

FREEDM has been compiled with Boost 1.46 and greater (including the new release 1.48) and is expected to work with those versions. We recommend installing the boost development packages for your system and using those, however, if you run into issues with that, we have always had success building them from source. The boost website provides a detailed guide on how to do this in the [Boost Getting Started Guide](http://www.boost.org/doc/libs/1_48_0/more/getting_started/)

## Building FREEDM

FREEDM uses CMake to generate make files. You can navigate into the Broker/src directory and invoke

    cmake CMakeLists.txt
    make

To build FREEDM without line client support, or

    cmake CMakeLists.txt -DUSE_DEVICE_PSCAD=ON
    make

if you need to enable the LineClient interface, which is used to interact with PSCAD

## Configuring FREEDM

FREEDM modules address messages using Universally Unique Identifiers (Referred to as UUIDs). Currently, the DGI generates the UUID from the hostname of the machine. One can always check the hostname of the machine using the unix `hostname` command.

Since UUIDs are generated from hostnames, it is important that the result of the `hostname` command is an identifier that can be reached by all participating nodes. A variation in hostname will cause a different UUID to be generated, which can cause the simulation to behave incorrectly. FREEDM provides two commands within the PosixBroker for verifying hostname configuration.

The first, -u will cause the Broker to print its own UUID and exit:

     # ./PosixBroker -u
     > e55a8948-6eeb-565c-85f1-1a4f7078d887

The second, -g will display the UUID of a remote host, as computed by a node:

     # ./PosixBroker -g r-facts4.device.mst.edu
     > 9e0f6504-8419-5e06-9283-9a47cb1255b0

If two nodes can generate the correct UUIDs for eachother, the network is probably well configured and can probably be left alone. Otherwise, one should begin by correctly setting their hostname. Setting a hostname is different on various Linux distrobutions, so how to set the hostname is left as an exercise to the reader.

If the machine in question is on a machine that assigns a DNS name to each machine, it is recommended that the system's hostname is set to that DNS name so that resolution can be handled by the DNS server. 

If this is not the case, one can still configure the hostnames statically, using /etc/hosts. This approach assumes the hostnames of the machines are unique and the IP adresses are static. After obtaining the hostnames and ip addresses of the machines  of the target machines, they should be entered into /etc/hosts. Below is an example from a testing environment using Virtual Machines (Each VM is configured with Host Only Networking)

    127.0.0.1 localhost.localdomain localhost
    192.168.56.101 BrokerNode0 #This machine
    192.168.56.102 BrokerNode1
    192.168.56.103 BrokerNode2

/etc/hosts will need to be set on each individual machine.
