DGI can only communicate with devices through adapters derived from `IAdapter`. This is a short tutorial on how to add a new adapter to the DGI.

# Creating a New Device Class

Create a new class inheriting publicly from `IAdapter`. The class needs to provide a public constructor and implement `IAdapter`'s three pure virtual functions:

```C++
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

# Current Adapter Interfaces: IBufferAdapter and ITcpAdapter
