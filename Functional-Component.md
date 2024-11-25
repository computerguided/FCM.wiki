_A device comprises one or more Functional Components which implement part of the device's functionality and behavior. The `FcmFunctionalComponent` is the base class for all Functional Components in the system. It can receive and send messages and features a finite-state machine to define the component's behavior._

## Defining a Functional Component

To implement specific functionality, a Functional Component must be defined. For convenience, this can be done using the `FCM_FUNCTIONAL_COMPONENT` macro.

```cpp
FCM_FUNCTIONAL_COMPONENT(NAME, ...)
```

The `NAME` is the name of the subclass. The `...` are the _state variables_ for the Functional Component.

As an example, the following defines an `Administrator` component.

```cpp
FCM_FUNCTIONAL_COMPONENT(Administrator,
    std::shared_ptr<ConfigurationDatabase> configurationDatabase;
    std::vector<std::string> pendingEvents;
);
```

This macro will expand to the following code.

```cpp
class Administrator : public FcmFunctionalComponent
{   
public: 
    using FcmFunctionalComponent::FcmFunctionalComponent;
    void initialize() override;
protected:
    void setStates() override;
    void setTransitions() override;
    void setChoicePoints() override;
    std::shared_ptr<ConfigurationDatabase> configurationDatabase;
    std::vector<std::string> pendingEvents;
};
```
If so desired, the Functional Component can also be defined using the above syntax.

This subclass will implement a specific part of behavioral functionality of the device which is reflected in the _name_ of the component when it is created in the device.

An example of creating a component is shown below.

```cpp
auto databaseManager = createComponent<FcmFunctionalComponent, FcmSettings>("Database Manager", settings);
```

As can be seen, the following methods are overridden and need to be implemented by the Functional Component:

- `initialize()`
- `setStates()`
- `setTransitions()`
- `setChoicePoints()`

These methods are described in detail in the following sections.

## Initialization

When a device is created, all the Functional Components are initialized as described in more detail in ["Initialization"](https://github.com/computerguided/FCM/wiki/Initialization).

By default, in the initialization, the `setStates()`, `setTransitions()` and `setChoicePoints()` methods are called. The Functional Component needs to override the `initialize()` method to add any additional initialization code.

## Setting the states

In a design, the _behavior_ of the Functional Component is typically expressed by a number of scenarios. From these scenarios it can be derived that the Functional Component can reside in a specific _state_.

The states are defined as strings and set in the `setStates()` method. For example:

```cpp
states =
{ 
    "Idle",
    "Processing",
    "Done"
};
```

The first state in the list is set to the initial state.

The names of states can be freely chosen, but it is good practice to have a state reflect the component's activity when residing in that state, in a sense that it answers the question as to what the component is currently doing, e.g. "I am &lt;State Name&gt;" (for example "I am Processing"). Doing this makes it much easier to understand the component's behavior.

In addition to the states defined by the user, two special 'states' are defined by default:

- The "*" state is defined to implement the concept of an "Any" state.
- The "H" state is defined to indicate that the component should return to the previous state when a transition occurs.

## Setting the transitions

The actual behavior of the component is defined by the transitions. These are defined inside the `setTransitions()` method. For example:

```cpp
void Administrator::setTransitions()
{
    addTransitionFunction<Control::Start>("Idle", "Processing", [this](const auto& message)
    {
        // ...Action...
    });

    // ...Add more transitions...
}
```

Adding transitions is described in detail in ["Adding state transitions"](https://github.com/computerguided/FCM/wiki/Adding-state-transitions).

## Setting the choice-points

Before ending up in a state, a transition can also route to a _choice-point_. This is a special kind of 'state' for which an _evaluation function_ is executed when the state is entered.

The evaluation function of a choice-point does not take any arguments and the evaluation is done based on one or more of the attributes - or state-variables - of the component.

The evaluation of a choice-point results in a logical value: true or false. Based on this result, the corresponding message "Yes" or "No" on the "Logical" interface is created and immediately processed. Note that each component has an implicit "Logical" interface by default.

By definition a choice-point has two transitions associated with the "Yes" and "No" message. These transitions in turn can also route to another choice-point if so required.

Inside the component, the choice-points are defined in the `setChoicePoints()` method. For example:

```cpp
void Administrator::setChoicePoints()
{
    addChoicePoint("Max clients reached?", [this]()
    {
        // ...Evaluation function...
    });
}
```

Although the name of a choice-point can be freely chosen, it would be good practice to formulate the name as a closed question that can be answered with "Yes" or "No" and as such have it end with a question mark (for example "Max clients reached?").

Adding choice-points is described in detail in ["Adding a choice-point"](https://github.com/computerguided/FCM/wiki/Adding-a-choice-point).


## Initialization

The construction does not define the states nor the state transition table nor the choice-point evaluation functions. To do this, virtual methods are defined which are to be overridden in the subclass.

```cpp
virtual void setTransitions() = 0;
virtual void setChoicePoints() = 0;
virtual void setStates() = 0;
```

These methods are called in the `initialize()` method.

First the states are set.
```cpp
setStates();
```

In the `setStates()` method the states can be added by setting the `states` attribute, for example as shown below.

```cpp
states =
{ 
    "Idle",
    "Processing",
    "Done"
};
```

It needs to be checked if the states are not empty. A runtime error will be thrown when the states were not set.

The first state - or 'initial' state - is set to the first state in the list of states.

Then the choice-points and transitions are set.
```cpp
setChoicePoints();
```

In the `setChoicePoints()` method, all the choice-point evaluation functions must be added by calling the `addChoicePoint()` method.

The choice-points are also added to the states list to be able to use this list when checking the transition table which is done in the next step.

```cpp
setTransitions();
```

Inside the `setTransitions()` method the transitions can be added by calling the `addTransitionFunction()` method, for example as shown below (see [Add a transition](#add-a-transition) for more details).

```cpp
addTransitionFunction<Logical::Yes>("Start processing?", "Processing", [this](const auto& message)
{
    // ...Action...
});
```

The state transition table is checked to see if it is not empty.
```cpp
if (stateTransitionTable.empty())
{
    throw std::runtime_error("State transition table is empty for component \"" + name + "\"!");
}
```

Note that the overridden initialization methods cannot be called inside the constructor of the base class as that would result in a call to the methods of the base class itself. Hence, the additional initialization step which needs to be part of the constructor of the device.

For subclasses of the `FcmFunctionalComponent` the initialization can be overridden for whatever reason (e.g. constructing specific state variables, starting a timer, sending a first message, etc.).

```cpp
void SomeFunctionalComponent::initialize()
{
    // ...Additional initialization code for SomeFunctionalComponent...
}
```

## State variables

As was described earlier, some attributes of the component are used inside state transition and evaluation functions. Those specific attributes are called state-variables as these can be technically seen as holding a kind of 'substate' of the component and influence the behavior of the component.

## Add a transition

A transition is uniquely defined by the combination of the state, interface and message. 

How a transition is added is described in detail in ["Adding state transitions"](https://github.com/computerguided/FCM/wiki/Adding-state-transitions).

