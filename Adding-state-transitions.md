_When defining a Functional Component, the developer needs to add state transitions to define the component's behavior._

To add a state transition to the state transition table, the component's `addTransitionFunction()` template method can be called.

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

In the example, the `nextState` is specified as “Correct server?”. The question mark indicates that the next state is one of the choice-points.

Note that when no action is needed, the code needs to specify that `this` is used as shown below in order to prevent the compiler from generating a warning.

```cpp
addTransitionFunction<Transceiving::ConnectReq>("Advertising", "Correct server?", [this](const auto& message)
{
    (void)this;
});
```