_To implement the asynchronous interfaces of a device, one or more Asynchronous Interface Handlers (A.I.H.) must be defined. The `FcmAsyncInterfaceHandler` class is the base class for all Asynchronous Interface Handlers._

To implement an Asynchronous Interface Handler, the `FCM_ASYNC_INTERFACE_HANDLER` macro can be used.

```cpp
FCM_ASYNC_INTERFACE_HANDLER(NAME, ...)
```

The `NAME` is the name of the subclass. The `...` are the _interface functions_ (and other methods and attributes) for the Asynchronous Interface Handler.

As an example, the following defines an `Backend Interface` handler.

```cpp
FCM_ASYNC_INTERFACE_HANDLER(Backend,
    void connect(const std::string& url);
    void disconnect();
    void keepAlive();
);
```

This macro will expand to the following code.

```cpp
class BackendInterface : public FcmAsyncInterfaceHandler 
{ 
    public: using FcmAsyncInterfaceHandler::FcmAsyncInterfaceHandler; 
    void initialize() override; 
    void connect(const std::string& url); 
    void disconnect(); 
    void keepAlive(); 
};
```

This subclass will implement a specific asynchronous interface of the device which is reflected in the _name_ of the component when it is created in the device.

An example of creating a component is shown below.

```cpp
auto backendInterface = createComponent<BackendInterface, FcmSettings>("Backend Interface", settings);
```

As can be seen, the `initialize()` method is overridden and need to be implemented by the Asynchronous Interface Handler. What this method does depends on the specific implementation.



