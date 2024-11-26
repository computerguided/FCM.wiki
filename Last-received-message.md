_In several circumstances it might be useful to store or access the parameters of the last received message. For example to use the value of one or more of its parameters in the evaluation of a choice-point._

## Accessing the message parameters

One way of accessing the last received message is to copy the values of the message parameters in designated state variables. However, since this is such a common mechanism, the `lastReceivedMessage` attribute is defined for a Functional Component in which the last received message is stored.

## Casting the last received message

Since the `lastReceivedMessage` attribute is stored as a `FcmMessage` base class, it needs to be first cast to the proper type. To do this, the `castLastReceivedMessage()` template method can be used.

An example of the use is given in the code below where the lastReceivedMessage is cast to the `Commands::DataReq` message.

```cpp
addChoicePoint( "Correct Id?", [this]()
{
    auto dataReq = castLastReceivedMessage<Commands::DataReq>();
    return dataReq->id == myId;
});
```

If the supplied interface and message type are incorrect, then a runtime error will be thrown, for example:

`Last received message cast to invalid message type "Commands:DataReq"!`