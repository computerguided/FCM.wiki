_If-statements can be replaced with choice-points to make the code more readable._

## Example

Consider an example in which a Functional Component is waiting for a `Commands:DataReq` message in the state “Awaiting Request”. When this message is received, the functional component needs to transition to the “Request Received” state. The request contains an id which needs to match the id of the component as stored in its `myId` state variable. When this is the case, the `Command:DataRsp` is sent. However, when the id is not correct, the `Command:DataRej` must be sent with the message parameter set to “Request with wrong id”. The corresponding state machine could be something like shown in the following figure.

![](https://www.plantuml.com/plantuml/img/JOz12i9034NtEKNeKl00TY4jYk1ETAakGYTei3DJ9wb5nRixbYxyk_1V7lnAZPBrleMhE4RsdJtHiJP9EfCO0FGceQD47kkKue1lGDp4O0TvCIxW0pbPOenRrpAIOb4F92RXSWfxllUiLap4BiM6LNCrSbFxmngM1xi2u3WxutmvkW16Oxx-_afSHUyfE2tNP9GL01K7boTy0G00)

The transition code for this state machine could be as given below.

```cpp
addTransitionFunction<Commands::DataReq>("Awaiting Request", "Request Received", [this](const auto& message)
{
    if (message->id == myId)
    {
        auto dataRsp = FCM_PREPARE_MESSAGE(Commands, DataRsp);
        sendMessage(dataRsp);
    }
    else
    {
        auto dataRej = FCM_PREPARE_MESSAGE(Commands, DataRej);
        dataRej->message = "Request with wrong id";
        sendMessage(dataRej);
    }
});
```

While this is technically correctly implemented, it does obscure what’s actually happening.

## Using a choice-point

A better way implementing a decision in the code is to make the condition-statement explicitly visible by using a choice-point as shown in the figure below.

![](https://www.plantuml.com/plantuml/img/VP3F2i8m3CRlUOgme-03k8D_60YxoD2JE96o1YskxMoYGyLtjniJTZAdXE-NV4cMB2h8tTPmCPgGR2DFrCHLC8qOxm3uQboZWhAu2i6t-0R4jNUoCo_26NmWHXmYXBck2HLZicgD67SktPPkTs991g08lYBcAFNOe7POHUP1ElbDoefJvaEWIdfmo4kNwqLa3fCZJkUz7K1l6gjHIugPjrOvpUckkoxw08pqI8ysIN5F_4_UU80bEHsVz0K0)

The corresponding transition code will then be as follows.

```cpp
addTransitionFunction<Commands::DataReq>("Awaiting Request", "Correct Id?", [this](const auto& message)
{
    (void)this;
});
addTransitionFunction<Commands::DataReq>("Correct Id?", Logical, Yes, "Received Request",
{
    auto dataRsp = FCM_PREPARE_MESSAGE(Commands, DataRsp);
    sendMessage(dataRsp);
});
addTransitionFunction<Commands::DataReq>("Correct Id?", Logical, No, "Received Request",
{
    auto dataRej = FCM_PREPARE_MESSAGE(Commands, DataRej);
    dataRej->message = "WARNING: request with wrong id";
    sendMessage(dataRej);
});
```

The choice-point that needs to be defined is done as given below.

```cpp
addChoicePoint("Correct Id?", [this]()
{
    const auto& dataReq = FCM_CAST_MESSAGE(lastReceivedMessage);
    return dataReq->id == myId;
});
```
