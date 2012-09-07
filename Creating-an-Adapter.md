DGIs can only communicate with devices through adapters derived from _IAdapter_. This is a short tutorial on how to add a new adapter to the DGI.

# Creating a New Adapter Class

Create a new class inheriting publicly from _IAdapter_. The class needs to implement _IAdapter_'s three pure virtual functions:

```C++
    /// Starts the adapter.
    virtual void Start() = 0;
    
    /// Retrieves a value from a device.
    virtual SignalValue Get(const std::string device,
            const std::string signal) const = 0;

    /// Sets a value on a device.
    virtual void Set(const std::string device, const std::string signal,
            const SignalValue value) = 0;
```

_IAdapter::Start_ will be called by _CAdapterFactory_ at the bottom of _CAdapterFactory::CreateAdapter_. _IAdapter::Get_ and _IAdapter::Set_ are called by _IDevice::Get_ and _IDevice::Set_, respectively. _IAdapter::Get_ and _IAdapter::Set_ are called by the device types themselves, and are responsible for retrieving and updating device signals - this is the main purpose of the adapter.

Concrete adapter classes should provide a public pointer typedef, a private constructor, and a public _Create_ function calling that constructor and returning a pointer of that type. For example:

```C++
public:
/// The type of a shared pointer to this class.
typedef boost::shared_ptr<CPscadAdapter> Pointer;

/// Creates a shared pointer to a new pscad adapter.
static IAdapter::Pointer Create(boost::asio::io_service & service,
        const boost::property_tree::ptree & details);

private:
/// Constructs a new pscad adapter.
CPscadAdapter(boost::asio::io_service & service,
        const boost::property_tree::ptree & ptree);
```

The parameters to your _Create_ function and constructor may vary as needed by your adapter's implementation. An explanation of the parameters to _CPscadAdapter::Create_ is given below.

# Updating CAdapterFactory

You will need to update _CAdapterFactory::CreateAdapter_ in order to allow creation of a new type of adapter. In the following example, the string variable _type_ corresponds to the type of the adapter as read from the [XML specification](https://github.com/scj7t4/FREEDM/wiki/Writing-the-adapter-specification).

```C++
    // create the adapter
    if( type == "pscad" )
    {
        adapter = CPscadAdapter::Create(m_ios, subtree);
    }
    else if( type == "rtds" )
    {
        adapter = CRtdsAdapter::Create(m_ios, subtree);
    }
    else
    {
         throw std::runtime_error("Attempted to create adapter of an "
            + std::string("unrecognized type: ") + type);
    }
```

Some adapters, like _CRtdsAdapter_, require knowledge of the devices they handle, but others, like _CPscadAdapter_, do not need such information. Currently, devices are only registered with an adapter if the adapter is a subclass of _IBufferAdapter_ (such as _CRtdsAdapter_). If your adapter will not subclass _IBufferAdapter_ but will require knowledge of the devices it is responsible for, you will need to make significant modifications to _CAdapterFactory::InitializeAdapter_.

# Current Adapter Interfaces

Your new adapter may be able to make use of an existing adapter interface.

## IBufferAdapter

_IBufferAdapter_ defines an adapter that possesses two buffers: a receive buffer and a transmit buffer. The receive buffer holds _DeviceSignals_ (currently floats) sent from an external interface, and the transmit buffer holds desired _DeviceSignal_ commands as determined by the DGI's load balancing module. Each buffer is implemented as a _std::vector_ and each index within the buffer corresponds to one _DeviceSignal_. The adapter possesses _std::maps_ for mapping _DeviceSignals_ to buffer indexes. The maps are populated by _IBufferAdapter::RegisterStateInfo_ and _IBufferAdapter::RegisterCommandInfo_, which are called by _CAdapterFactory_ upon creation of any adapter that inherits from _IBufferAdapter_. See _CAdapterFactory::InitializeAdapter_ for details.

_CRtdsAdapter_ inherits from _IBufferAdapter_.

## ITcpAdapter

_ITcpAdapter_ defines an adapter that connects to an external interface via TCP for sending and/or receiving data. Naturally, _ITcpAdapter_ possesses a socket used for TCP communications. The constructor expects a _boost::asio::io_service_, which will manage the adapter's TCP socket, and a _boost::property_tree::ptree_ containing host and port info. (_CAdapterFactory_ will pass the XML subtree of the Info tag, which is expected to contain host and port data, when it constructs an adapter derived from _ITcpAdapter_.) Currently, the entire device architecture uses one _io_service_, which _CAdapterFactory_ passes to _ITcpAdapters_ when they are created. (See "Updating CAdapterFactory" above.) The socket is connected to an external host and port by calling _ITcpAdapter::Connect_. Subclasses are responsible for calling _ITcpAdapter::Connect_ within the implementation of _IBuffer::Start_.

Both _CRtdsAdapter_ and _CPscadAdapter_ inherit from _ITcpAdapter_.