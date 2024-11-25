_In some cases, a Functional Component might need to handle the same message in several states. This can be implemented by adding a transition for each state. However, this makes the state diagram and state transition table less straightforward. The following sections describe two methods of handling this situation._

## Example

Consider a simple example of a database connection. When the connection is established (e.g. by a handler), the `Database:ConnectedInd` is received. The connection can be used to add and remove data. This could for example be initiated by another connected functional component that sends the `Command:AddInd` and `Command:RemoveInd` respectively, where it is assumed that the corresponding database action can take considerable time. The corresponding state diagram could be as shown below.

![](https://www.plantuml.com/plantuml/img/TL71IWD13BtdAqAFmdw0UwWjLQ4NaNeI5ObDqC5EPfc9IXN_tPdjx7OHUXcIzrxUIvX5CehsuNVmvbXGV6TxP4dRw3fpGG7IkzEE8dbSnXY-y0SGhuFQdViMF8VVh30omIMpqzVQh7adjLm5LTcQSEqtuiDdKGxyxVDLdqe9PvTaz4997hN7BcO03sTFsCmFZb3UqescsE8mquxWMXdWA6dom92QzQlWFIctFIH5Ev7EwnqJNGPwmqeKjt7dIVf6YFU7v85j_crwB-aqUHC0nYsRKpSUKnQYdF_j3m00)

Now suppose that the connected database sends regular keep-alive messages to ensure that the connection is still available. The client is then required to reply with a response. If this must be added to the behavior, the corresponding transition must be added to each state as shown below as it can be received in any state.

![](https://www.plantuml.com/plantuml/img/TPB1IWGn38RlUOgmHs4Um3de3gl28eYC9r6HkerQdAQrxQwiuhlRpap7kZANqYHV_kGlNVeWNDZg3bwL92Hjmnub-OrJDYZ30FvDiHLEQ6oSCn_u1OWNXiED-YGyXkz811486oaLlup1MdOqNbU6cJQ1v1YtfCqkaRb-_NZUJnKU5sSYY2VXwPxxtEa2uExe0QkJGH7IcQ9956lCFVMKNBC4-4Mgs92dHdvbj1Oiwpv5YItGhOtmOAL0O-A0czlXaiWsdTfHI-y0er3LqND87TbgqT2IaFiadjbo_d_PmLhMELpZblnyySe0JCymQs3QvmzQFD_CJajY6R_H3m00)

While this is technically correct, it means that the `Database:KeepAliveInd` transition needs to be handled in each state, making both the state diagram and state transition table less straightforward. To handle these types of situations, there are two options that are discussed in the following sections.

## Adding multiple-states transition

On the coding side, a practical way of adding a multiple-states transition is using the `addMultipleStatesTransition()` template method in combination with the concept of the ‘history-state’.

```cpp
template<typename MessageType, typename Action>
inline void addMultipleStatesTransition(const std::vector<std::string>& states, const std::string& nextState, Action action)
```

The code for the example will then be as given below, where the history-state is indicated by “H”.

```cpp
addMultipleStatesTransition<Database::KeepAlive>({"Connected", "Removing", "Adding"}, "H", [this](const auto& message)
{
    databaseInterface->keepAlive();
});
```

**_Note the use of the parentheses and curly brackets to define the list of states!_**

The result of this is that a transition is added for each one of the listed states. By defining the next-state as “H”, the state machine returns back to the previous state (i.e. creating the self-transition).

While this reduces the amount of code that needs to be added, the state diagram and state-transition table would typically not be changed as the transition still needs to be added for each state. To solve this problem, the concept of a ‘wildcard’ state can be used as described in the next section.

## Wildcard state to history

The other way of handling the multiple-states transition is to use the concept of a ‘wildcard’ state – or ‘any-state’ – which is indicated by a “*” and typically works together with the concept of the history-state.

Considering the example, the diagram can be changed as shown below.

![](https://www.plantuml.com/plantuml/img/TP7TIWCn48Nlvoc6NXRs0ToBjikgM8GYzKfgaTWPQd0pMPAehEAxc-m_Gc_2pfalSyviDZue5pvC1M-Q6DdKeK5YVtAw3jeAW7_NKYkd31REsI_y0SHRA-5HVpDUmMyaWWgC1P6MSrzigUB-ixGYV0fCVRrdOpydif06bSV5SZ4CAXzURjeOIRvMGRqgpy_IQkj87PP7p5QT1QGpLQCBvZZSoKTnAmGm8LcyCCI8V6cDKK9vAt5YP-YgNsp6HQ4Ts3VIj37pp7tFYfhEUUXc_v8-iR_St5c0CMLsQSV99Vt9X1tkZdFWdhakAjqj1XiMYg_z1m00)

In code this can be added as follows.

```cpp
addTransitionFunction<Database::KeepAliveInd>("*", "H", [this](const auto& message)
{
    databaseInterface->keepAlive();
});
```

In the state-transition table this can be added as follows.

| State | Interface | Message | Next state | Actions |
|:---|:---|:---|:---|:---|
| *  | Database | KeepAliveInd | H | Call `databaseInterface->keepAlive();` |

## Using wildcard state as a bypass

Note that the transition coming out of an any-state does not always have to go to the history-state. As an example, assume that to allow for a graceful disconnection, the `Database:DisconnectInd` can be received and that this would mean that the state can return back to “Idle”. This can then be changed in the state diagram as shown below.

![](https://www.plantuml.com/plantuml/img/TPBTIiGm48NlynJ3NYxq0Up5kgMhk0WYwvMiYyJEeC5cKfAeLF7TJTBq1s5lIkRCbpbdGhVEI-i_T2lU51AGxdmFIAwnglFAi13kNN4dhTHGMMk-u4S0N1ls3-gRu4By1i9BJr0XAdxDnHvRoiVQC5FZ2NDz86q-PxBY7gI3rNer3ghldwzIZ2Zlf9Slqj4J9-qoKCVr2OhDO27YDrQJ2vGmtYadSSyen8mKuS8O8_2rqLeobacYo2xGJLvimGKX3SoDE6tAl70_aCH-S1wxnR-aZ-JED--C45FAujoEiqjyoK0TRqxB_YrHLxLgs2iX-UsMq4wvPXYU9cs9CVmIVm00)

In the state transition table this can be added as follows.

| State | Interface | Message | Next state | Actions |
|:---|:---|:---|:---|:---|
| * | Commands | KeepAliveInd | H | Call `backendInterface->keepAlive();` |
| * | Commands | DisconnectInd | Idle | Cleanup data administration. |

Note that it is also possible to add choice-points after the any-state as these are not ‘real’ states.