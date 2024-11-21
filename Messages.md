_A message is a data structure that is used to send data and events between components. A message is identified by a name and is sent to a receiver on an interface._

## Defining a message on an interface

All messages are subclasses from the `FcmMessage` class and defined inside an interface definition using the `FCM_DEFINE_MESSAGE` macro.

```cpp
#define FCM_DEFINE_MESSAGE(NAME, ...)
```

The macro takes two arguments: the name of the message and the parameters of the message. As an example, the following defines a "Connection" interface with a `ConnectReq` message with the URL as a parameter and a `ConnectAck` message with no parameters:

```cpp
FCM_DEFINE_INTERFACE(Connection,
    FCM_DEFINE_MESSAGE(ConnectReq, std::string url),
    FCM_DEFINE_MESSAGE(ConnectAck)
);
```

## Preparing a message

Before a component can send a message it needs to instantiate the proper class as defined in the corresponding interface file. This is done by the convenience `FCM_PREPARE_MESSAGE` macro:

```cpp
#define FCM_PREPARE_MESSAGE(MESSAGE, INTERFACE, MESSAGE_TYPE)
```

The created local variable as specified in the macro’s `MESSAGE` argument can be used to set the parameters of the message.

The example below shows the preparation of the "ConnectAck" message on the "Connection" interface which will be instantiated in the local `connectAckMessage` variable.

```cpp
FCM_PREPARE_MESSAGE(connectAckMessage, Connection, ConnectAck);
```

## Setting the parameters of a message

When a message is prepared, the local variable can be used to set the parameters of the message. As an example, the following sets the `url` parameter of the "ConnectAck" message as prepared in the `connectAckMessage` variable in the previous example:

```cpp
connectAckMessage.url = "https://example.com";
```

## Sending a message

When the parameters of a message are set, it can be sent using the `FCM_SEND_MESSAGE` macro:

```cpp
FCM_SEND_MESSAGE(connectAckMessage);
```
