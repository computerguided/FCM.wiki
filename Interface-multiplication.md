_The interface of a component can be multiplied in case more than one component needs to be connected to the interface._

## Example

An example of an "Administrator" component that needs to be connected to multiple "Client" components is given in the figure below.

![](https://www.plantuml.com/plantuml/img/PP2n2i8m48RtUugZamw5PdGGAeBW9eYJY1pjAS4qASavgFZkXbf3r37tVVn_xkeWvENQ6GWNRNlor67ZkjvPjhALcs7qt0ZPi-5CUG3YsWhx4pMySb7LTyOvpk09C9dYhcz9-5WX1IpUZtrrA3AaSgGYWbIBYxRJLWVn9Cvdymtvm7vCNHeTPqFgdw5oOmZ_YiGoVV0N63v9eWeWBLAcTaWRZFQd5A1csyPRlW00)

Note that this a typical use case where a 1-to-N relationship is constructed.

## Simplified diagram

The diagram from the example above can be simplified as shown in the figure below.

![](https://www.plantuml.com/plantuml/img/LSyz2y9030RWFRyYTDAXYvk3K144Dw4uYKDeenpUvKekWX_qltjggRg5v7qVI9MCr2x1GpexwKWfO1D35uN5QhjvHkN6I4wUVo8FGDo8iHwfuNNCKNTdNE0SUe2nZyisE779b2mgZ13Ehbd8n6IAkwubOwI4nMVS7ufy-HfRqiJw3goyovlYrVoJiHoOV1YySkX1Zr2njFd39m00)

## Creating multiplied components

The "Administrator" component can be created in the standard way.

```cpp
auto administrator = createComponent<Administrator>("Administrator", settings); 
```

Good practice is to add the components that are multiplied to a vector as shown in the code below. Note that the name of each "Client" component is constructed using the index, e.g. "Client[0]", "Client[1]", etc.

```cpp
std::vector<std::shared_ptr<Client>> clients;
for (int i = 0; i < numClients; i++)
{
    auto client = createComponent<Client>("Client[" + std::to_string(i) +"]", settings);
    clients.push_back(client);
}
```

## Connecting multiplied interface

Since in the example the clients are added to a vector, this can be used when connecting the "Clients" to the "Administrator" in the same order, as shown in the code below.

```cpp
for (const auto& client : clients)
{
    FCM_CONNECT_INTERFACE(Update, administrator, client);
}
```

## Sending a message on a multiplied interface

When in the example the “Administrator” component wants to send a message to a specific “Client”, the index must be specified as the second argument in the `FCM_SEND_MESSAGE` macro as shown in the transition code example below.

```cpp
auto updateReq = prepareMessage<Update::UpdateReq>();
auto clientIndex = indexOfNextClient();
updateReq->data = pendingData;
sendMessage(updateReq, clientIndex);
```

## Receiving a message on a multiplied interface

Note that when a message is received on a multiplied interface, the index is part of the default message data. It can be accessed via the `interfaceIndex` member of the message data structure as shown in the transition code example below.

```cpp
addTransitionFunction<Update::UpdateAck>("Updating", "Next client?", [this](const auto& message)
{
    auto clientIndex = message->interfaceIndex;
    clients[clientIndex]->updated = true;
});
```
