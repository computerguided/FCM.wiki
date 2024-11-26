_In some cases, a Functional Component might need to loop through a list of connected clients or similar. This can be implemented by adding a transition for each client. However, this makes the state diagram and state transition table less straightforward. The following describes a method of handling this situation._

## Example

Consider an example in which a server has a component that takes care of updating connected clients when the database is updated which is indicated by receiving the message `Database:UpdatedInd`. The action that is required is then to loop through the list of connected clients and send a `Client:UpdateReq` to each one and await the response.

At first, it seems like this requires a for-loop in the transition code. However, a better way of doing this is to implement the loop in the state machine.

## State machine loop

To implement a loop in the state machine, two state-variables are defined.

```cpp
std::vector<ConnectedClient> connectedClients;
uint clientIndex;
```

The state diagram that could be used to implement this could then be as given below.

![](https://www.plantuml.com/plantuml/img/LP1D2i9038NtEKLmANW0kz1AHN1JH74XAXATe8Fjp30JyG_lRbixefkGbtpl4P868I-Nie2JLenSEhcZud3msecs1Y2SjN7agSIHz_QAJq2SM2CB_M3imwiYX8HngWfkswLJ9DeSaG9sejYOhD1if1CDsMoNyqqQg6uYCAo8TNUBlS4d4-fQgsX8S4n2UmgSDE6ifaO1n7Nhgx3S_Ww_LoMuuW3mrN_Hdnj2cpmF3Y1beweFlG40)

The possible code for the transitions is given below.

```cpp
addTransitionFunction<Database::UpdateInd>("Idle", "Next Client?", [this](const auto& message)
{
    clientIndex = 0;
});
addTransitionFunction<Logical::Yes>("Next Client?", "Updating", [this](const auto& message)
{
    auto databaseUpdatedInd = castLastReceivedMessage<Database::UpdatedInd>();
    
    auto clientUpdateReq = prepareMessage<Clients::UpdateReq>();
    clientUpdateReq = databaseUpdatedInd->data;
    sendMessage(clientUpdateReq, nextClient);
});
addTransitionFunction<Logical::No>("Next Client?", "Idle", [this](const auto& message)
{
    databaseInterface.updated();
});
addTransitionFunction<Client::UpdatedInd>("Updating", "Next Client?", [this](const auto& message)
{
    clientIndex++;
});
```

The choice-point that needs to be defined is as given below.

```cpp
addChoicePoint("Next client?", [this]()
{
    return clientIndex < connectedClients;
});
```