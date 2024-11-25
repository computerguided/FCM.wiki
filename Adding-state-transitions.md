_When defining a Functional Component, the developer needs to add state transitions to define the component's behavior._

## Using the `addTransitionFunction()` template method

The `addTransitionFunction()` is an inline template method defined as follows:

```cpp
template<typename MessageType, typename Action>
inline void addTransitionFunction(const std::string& state, const std::string& nextState, Action action);
```

As an example on how to use this method, consider a component that is waiting for a connection request ("ConnectReq" on the "Transceiving" interface) from a server. When the connection request is received, the component can be transitioned to the next state.

```cpp
addTransitionFunction<Transceiving::ConnectReq>("Advertising", "Correct server?", [this](const auto& message)
{
    timerHandler->cancelTimeout(timerId);
    serverId = message.serverId;
    connectionId = message.connectionId;
});
```

In the example, the `NEXT_STATE` is specified as “Correct server?”. The question mark indicates that the next state is one of the choice-points.

Note that when no action is needed, the code can be simplified by using a lambda function that does nothing.

```cpp
addTransitionFunction<Transceiving::ConnectReq>("Advertising", "Correct server?", [](const auto& message)
{
    // NOP
});
```