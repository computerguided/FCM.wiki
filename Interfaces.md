_To be able to exchange data and events, components have a list of connected 'interfaces' on which messages can be sent. In this section, the concept of interfaces is explained._

## Description

An interface is a connection between two components. It is a way to [send messages](https://github.com/computerguided/FCM/wiki/Messages) to a Functional Component which can then be handled in its state transition table. An interface is identified by a name and is 'connected' to a component by a pointer to the receiver.

## Specifying an interface

The base class for all interfaces is `FcmInterface`, which is an abstract class and as such cannot be instantiated (constructor is protected).

```cpp
class FcmInterface
{
protected:
    FcmInterface() = default; // Protected constructor
};
```

It is good practice to define each interface as a subclass of `FcmInterface` and to place it in a separate header file. In the file a class is defined with the name of the interface. Inside this class the messages are defined that can be sent on the interface.

To set the interface the `FCM_SET_INTERFACE` macro is defined.

```cpp
#define FCM_SET_INTERFACE(NAME, ...)
```

To define a message for an interface, the `FCM_DEFINE_MESSAGE` macro was defined.

As an example, consider the following definition of the interface which is called `UdpEvents` and has a message `UdpMessageInd`.

```cpp
FCM_SET_INTERFACE(UdpEvents,

    FCM_DEFINE_MESSAGE( UdpMessageInd,
                        std::string message{}; );
);
```

The uniform initialization syntax (`{}`) is used to ensure all members are initialized without specifying explicit default values. This is to prevent warnings, for example in this case "_Constructor does not initialize these fields: message_" when using Clang-Tidy.