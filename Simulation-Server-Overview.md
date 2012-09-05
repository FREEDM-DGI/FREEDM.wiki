This tutorial describes the basic architecture of the simulation server and shows
how to extend it to interface with new pieces of external code.  It is intended for
programmers who need to expand the functionality of the simulation server.

# Simulation Server Architecture
The following diagram illustrates the simulation server classes and their relationships:

![Simulation Server Architecture](http://i.imgur.com/zVoBL.png)

The simulation server consists of a set of two device tables known as the state table and
the device table.  The state table stores state variables received from a power simulation
or some physical hardware, while the command table stores cyber commands received from the
DGI.  These tables are instances of the SDeviceTable structure shown at the top of the
architectural diagram.

The device tables are shared across the power hardware and all instances of the DGI nodes.
Because of this, each table has an associated mutex used to ensure mutual exclusion.  These
mutex are encapsulated inside of the CTableReadLock and CTableWriteLock classes.  Ownership
of an instance of either of these classes guarantees shared read access or unique write
access to a device table.

The lock objects are distributed to other classes through the CTableManager multiton.  The
table manager stores the device tables and has public member functions which obtain read
and write locks on behalf of another function.  Because the table manager is a multiton,
its member functions can be accessed anywhere in the simulation server code base.

The class returned by the table manager member functions is an instance of a CTableLock.
The table lock is a templated class instantiated on either CTableReadLock or CTableWriteLock.
A templated lock class is used to prevent the duplicate code that would be produced if each
lock type needed to implement its own member functions.  It provides a set of functions that
can be used to manipulate the device table without allowing mutual exclusion to be violated.

These classes comprise the orange portion of the architectural diagram and are related to
the storage and access of data throughout the simulation server without violation of mutual
exclusion.  The green portion of the diagram allows external code to access the data stored
in the device tables.  A set of adapters are defined for external access, where an adapter
defines a message passing protocol used to communicate with the simulation server.

The CAdapter base class handles the XML specification details for concrete adapter instances.
It reads the XML entries for each adapter and modifies the device tables to store the variables
specified by the XML file.  Although instances of CAdapter objects can be created, they do not
define a message passing protocol and cannot be used in a meaningful way.

The concrete adapter instances are CAdapterSimulation, CAdapterPscad, and CAdapterRtds.  Each of
these classes defines a HandleConnection() function that uses a TCP socket to communicate with
an external application.  CAdapterSimulation refers to the PSCAD / RTDS power simulation, while
the other two adapter classes refer to communication protocols used by the DGI.

IServer implements the TCPv4 server used by the concrete adapter instances.  It is a virtual base
class that handles a single client connection at a time.  Each client is sent to the pure virtual
HandleConnection() function defined by the adapter instances.

All external code, whether from the physical hardware or the cyber software, resides in the blue
portion of the diagram.  It communicates with an adapter instance through the IServer base class,
obtains a CTableLock from the CTableManager over one of the device tables, and somehow manipulates
the data stored in the table.

# How-To: Create a new Adapter
An adapter class must have the following structure:

    class CAdapterInstance : public IServer, public CAdapter
    {
    public:
        CAdapterInstance(unsigned short port, const boost::property_tree::ptree & tree)
            : IServer(port), CAdapter(tree) {}
    private:
        virtual void HandleConnection();
    };

The IServer constructor will provide protected member variables m_socket and m_id.  m_id stores
the port number and can be used as a unique identifier for the adapter instance in debug output.
m_socket stores a client connection which is guaranteed to be an open socket connection to some
external entity at the start of any call to HandleConnection().  m_socket can be used inside of
the handle connection function to receive data from and send data to the external client.

The CAdapter constructor will provide the protected members m_StateDetails and m_CommandDetails.
These members store the XML device specification if the adapter needs to demux byte streams sent
by the client.  Index i of m_StateDetails will give the device signal name of the data specified
in the ith index of the state variable specification.  The same holds for m_CommandDetails and
the command specification.

Note that these constructors handle client connection, client termination, and data allocation.
The adapter instance only needs to use the provided protected member variables to manipulate the
device tables according to the message passing protocol it implements.  Refer to the implemented
adapter instances for example implementations.  CAdapterSimulation is the easiest to follow.

Once an adapter class has been created, it must be added to the ReadXML() function in PosixMain.
The if...else if...else block should be extended to include an additional case for the new adapter.
If the CAdapterInstance class above should use the identifier "instance" in the XML specification,
then the following code should be added:

    else if( type == "instance" )
    {
        adapter.reset( new adapter::CAdapterInstance(port,child.second) );
    }
    else
    {
        throw std::logic_error("Unknown Adapter Type");
    }

This change will create and store a new CAdapterInstance when the XML specification lists the type
of an adapter as "instance".  No other changes need to be made to integrate a new adapter instance
with the simulation server.