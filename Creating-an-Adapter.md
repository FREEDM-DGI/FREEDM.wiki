DGIs can only communicate with devices through adapters derived from `IAdapter`. This is a short tutorial on how to add a new adapter to the DGI.

# Creating a New Adapter Class

Create a new class inheriting publicly from `IAdapter`. The class needs to provide a public constructor and implement `IAdapter`'s three pure virtual functions:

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

`IAdapter::Start` will be called by `CAdapterFactory` at the bottom of `CAdapterFactory::CreateAdapter`. `IAdapter::Get` and `IAdapter::Set` are called by `IDevice::Get` and `IDevice::Set`, respectively. IAdapter::Get and IAdapter::Set are responsible for retrieving and updating device signals - this is the main purpose of the adapter.

# Updating CAdapterFactory

You will need to update `CAdapterFactory::CreateAdapter` in order to allow creation of a new type of adapter. In the following example, the string variable `type` corresponds to the type of the adapter as read from the [XML specification](https://github.com/scj7t4/FREEDM/wiki/Writing-the-adapter-specification).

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

Some adapters, like `CRtdsAdapter`, require knowledge of the devices they handle, but others, like `CPscadAdapter`, do not need such information. Currently, devices are only registered with an adapter if the adapter is a subclass of `IBufferAdapter` (such as `CRtdsAdapter`). If your adapter will not subclass `IBufferAdapter` but will require knowledge of the devices it is responsible for, you will need to make significant modifications to `CAdapterFactory::InitializeAdapter`.

# Current Adapter Interfaces

Your new adapter may be able to make use of an existing adapter interface.

## IBufferAdapter

`IBufferAdapter` defines an adapter that possesses two buffers: a receive buffer and a transmit buffer. The receive buffer holds `DeviceSignal`s (currently floats) sent from an external interface, and the transmit buffer holds desired `DeviceSignal` commands as determined by the DGI's load balancing module. Each buffer is implemented as a `std::vector<DeviceSignal>`. Each index within the buffer corresponds to one `DeviceSignal`. The adapter possesses maps for mapping `DeviceSignal`s to buffer indexes. The maps are populated by `IBufferAdapter::RegisterStateInfo` and `IBufferAdapter::RegisterCommandInfo`, which are called by `CAdapterFactory` upon creation of any adapter that inherits from `IBufferAdapter`. See `CAdapterFactory::InitializeAdapter` for details.

`CRtdsAdapter` inherits from `IBufferAdapter`.

## ITcpAdapter

`ITcpAdapter` defines an adapter that connects to an external interface via TCP for sending and/or receiving data. Naturally, `ITcpAdapter` possesses a socket used for TCP communications. The constructor expects a `boost::asio::io_service`, which will manage the adapter's TCP socket, and a `boost::property_tree::ptree` containing host and port info. (`CAdapterFactory` will pass the XML subtree of the Info tag, which is expected to contain host and port data, when it constructs an adapter derived from `ITcpAdapter`.) Currently, the entire device architecture uses one `io_service`, which `CAdapterFactory` passes to `ITcpAdapter`s when they are created. (See "Updating CAdapterFactory above.) The socket is connected to an external host and port by calling `ITcpAdapter::Connect`. Subclasses are responsible for calling `ITcpAdapter::Connect` within the implementation of `IBuffer::Start`.

Both `CRtdsAdapter` and `CPscadAdapter` inherit from `ITcpAdapter`.