_In some circumstances it might be useful to be able to resend the last received message to simplify the implementation of the state machine._

## Example

Consider an example of a state machine for a “Database Manager” which resides in a certain state “Idle” and can receive a message to add something to the database (`Database:AddInd`) or remove something from it (`Database:RemoveId`). These messages contain the parameter `id` that needs to be checked. If it is not correct, the message can be ignored. In case the `id` is correct however, the indication can be forwarded to the database. When the database is ready with the action it will respond with `Database:ReadyInd` which contains the number of elements currently in the database. When something was added, then the state can return to “Idle”, but when something was removed, it must first be checked whether the database is empty.

This behavior can be implemented in the state machine shown in the figure below.

![](https://www.plantuml.com/plantuml/img/TPB1JiCm38RlUGfhHwG-03kCJGEaNT0qJcWW56O34MrI9TxGDl7kk4dAsdLSsjh_vzz_eau3Qy_RgbIV1WcegdaFI67ZJSt6MQN2bx6rzhg2cVVk6uuAuDvPVZG7Wclr8mHh9bXHvNR6VkHoXdWg5bZIEPRh-V9rxhod3KU5G0SOfSzdcnKmU3CQyB8XmlB-ZxoBnscWMytwJGVnZ3s1b5fVlK0nIU5KyuHYMqjZ46aCxVWuTHOMyy3aB507bRBXrC1EXjfR4Fw9mWKavnBzmNKjcXsYfTiTJ4UrF_gtgKXPqvNqJgHntmPDQb7IEvziyewizTnpZixE2xvJiYX_s2y0)

Although the check of the messages is the same, two choice-points ("Add Correct Id?" and "Remove Correct Id?") are required because the processing is different. While this is technically not a problem, it does make the state machine more complex, especially when there would be even more messages that need to be handled in a similar way (e.g. `Database:ReadInd`, `Database:ChangeInd`, etc.).

## Resending the last received message

For the purpose of simplifying the implementation of the state machine by resending the last received message, FCM introduces two mechanisms:

* `lastReceivedMessage` \
  This is an attribute of a Functional Component in which the last received message is stored.

* `resendLastReceivedMessage()` \
  This is a method of a Functional Component that resends the last received message as stored in `lastReceivedMessage`.

The `resendLastReceivedMessage()` method replaces the last received message at the top of the message queue, whereby it will be _immediately_ received again by the Functional Component before any other incoming messages are processed.

Using these mechanisms, the state machine can be simplified as shown in the figure below.

![](https://www.plantuml.com/plantuml/img/RPB1JiCm38RlVWfhHwG-03l0fW7IBcY24zeGCes1Y3Qf4c_JXdXtqZPjaubBbFZ__lXtb8KNShAlA_ZIYf7hHawes9TEDwAj0V3VsZJagCQbS_Q8Fu3uO8qywpFZDVm6GaWODywMxBqsdx6mLXN7xHFNzj0gyRpQlAsiSrmAaiVPiDVgTZOHzrsMLhyZeNVol3DTBK00swjNB6xw9j2kM8HZSl4S1zjygTJQg9qP2rqU3ZM0n17yqn31_y8-asExe3nQW0IzD5uqpj1z4-ZXFL8soJJAHSKVqe_LlqR6apeD8_HgqV5ZofW_QbduBD8a_NFvWeqAt-CF)

In this state machine, the “Yes” transition for the “Correct id?” choice-point would be like given below.

```cpp
addTransitionFunction<Logical::Yes>("Correct id?", "Processing", [this](const auto& message)
{
    resendLastReceivedMessage();
});
```

By doing this, the received `Database:AddInd` or `Database:RemoveInd` messages will be received again in the “Processing” state and can be handled because at that point it is ensured that the `id` parameter of the message is correct.

Note that the ‘messages’ on the “Logical” interface (i.e. `Logical:Yes` and `Logical:No`) are not stored in the `lastReceivedMessage`.
