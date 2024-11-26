_The state transition table is a data structure that is used to define the behavior of a functional component. It is a table that contains the states, the messages the functional component can react to, and the actions that are executed when a state transition occurs._

A _state machine_ defines the behavior of a Functional Component by defining a structured deterministic behavioral model in which a Functional Component resides in a specific _state_ and can only exit this state and move to another state due to a _message_. Moving from one state to another state is called a _transition_.

In FCM also the concept of a _choice-point_ is defined. A choice-point is a special kind of state with only two transitions: "Yes" and "No" on the "Logical" interface. By definition, the name of a choice-point ends with a question mark in order to distinguish it from a regular state.

Typically, a developer will first define the state diagram of the Functional Component. As an example, consider the following state machine diagram for a "Door Controller" functional component:

![](https://www.plantuml.com/plantuml/png/XP7DYjim4CVlUeh1nq8Ue3wq6xmi14fRwksXDAMerh0LqOUHv8RjikzUIPOwmR799KYPd_uVupiVk0kJLkot50Yen_0C0ltWv1YaDOpvapGZTrp3tZbxXXS6y61DwELVXBViDHA11uJ1wX6uX-RUMWTT99nL2bq3BnKv28Nbs0TknA_dSljgJiQUJNw-FtCP88aSJO_6MzSKweCTJYZ-Fr6NrqyZcdBC0ecTNvDe5bWJbUQ9LETxZTnz_YdzR9o53lvOZDytX0pA-W9qwPY6xFkR7x3RlPjRi_GByLQAGvjYHACsDRt7W4D0SJ22iKgajtKnRLre-mKLSe_fLQOhaMXAqiAbV3eNd938BpVLmZVqX6JDjDWu-6WPM-BPaTP3deKXJuAIPEMpst9OlslnpFRqztQp159WsbUFEN94ZkPHQhHJI4jJv7Wh_dgu6LYmroKfo5w8H_xKwPY3lgMsVp3-IucemaRHw-mHMUtBM9tkfl5cJuANFGb-u5AjhsGx0ys9tawnmAyYvp7bU6LtQCIarJy0)

Since a state machine does not specify the actions that are executed when a state transition occurs, these are defined separately. This is done in a _state transition table_ which has the following columns:

* _State_: the current state of the component.
* _Interface_: the interface on which the event is received.
* _Message_: the message that causes the state transition.
* _Action_: the action that is executed when a state transition occurs.
* _Next state_: the state to move to after the action has been executed.

As an example consider the following state transition table for the above state machine, where the _Actions_ column is still empty and can be filled in with the appropriate actions.

| State | Interface | Message | Next State | Actions |
|:------|:----------|:--------|:-----------|:-------|
| Idle | Sensing | DoorDetectedInd | Standby |  |
| Standby | Control | ReleaseDoorInd | Await Door Sensor |  |
| Await Door Sensor | Sensing | DoorSensorInd | Closed? |  |
| Closed? | Logical | Yes | Await Lock Sensor |  |
| Closed? | Logical | No | Open |  |
| Await Lock Sensor | Sensing | LockSensorInd | Is locked? |  |
| Is locked? | Logical | Yes | Locked |  |
| Is locked? | Logical | No | Unlocked |  |
| Open | Sensing | DoorSensorInd | Unlocked |  |
| Open | Control | SetLockInd | Open |  |
| Open | Timer | Timeout | Open |  |
| Unlocked | Sensing | LockSensorInd | Locked |  |
| Locked | Sensor | LockSensorInd | Unlocked |  |
| Locked | Control | AddTagCmd | Locked |  |
| Locked | Control | RemoveTag | Locked |  |
| Unlocked | Sensing | DoorSensorInd | Open |  |
| Unlocked | Control | SetLockInd | Locking |  |
| Locking | Sensing | LockSensorInd | Locked |  |
| Locking | Sensing | LockFailInd | Unlocked |  |
| Locked | Control | SetLockInd | Unlocking |  |
| Unlocking | Sensing | LockSensorInd | Unlocked |  |
| Unlocking | Sensing | UnlockFailInd | Locked |  |

When the developer has created the state diagram, the state transition table can be automatically generated using the tooling as available in the [FCM tools repository](https://github.com/computerguided/fcm-toolsl).

