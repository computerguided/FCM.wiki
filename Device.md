_The abstract `FcmDevice` class is the base class for all devices._

## Definition

Some of the actors of a system can be denoted as _devices_. On an abstract level these devices are characterized as having a certain state (or combination of states) and demonstrate deterministic _behavior_.

A device can be a real physical device - like a network node - just as well as a separate software module – like an application, service or task – that communicates with other software entities on a larger OS.

Furthermore, a device has:

* _Functional components_: The functionality and deterministic behavior of the device is implemented in a modular way in a number of _Functional Components_ that have internal state machines and operate in a synchronized manner.
* _Interfaces_: The components are interconnected via _Interfaces_ via which components can exchange _messages_.
* _Message queue_: There is one shared message queue.
* _External interfacing_: All interfacing to the 'outside world' (such as IO hardware) is implemented by _Asynchronous Interface Handlers_ that convert the asynchronous outside world into synchronous messages and offer a function interface that is used by the functional components to initiate asynchronous actions.
* _Run-loop_: The device has a _run-loop_ that waits for messages and processes the messages one-by-one in the message queue.

## Usage

A proprietary device is created by deriving a class from `FcmDevice`, defining its constructor. Typically, this constructor is very simple and will only take some settings as parameters. For example:

```cpp
explicit DoorsControllingSystem(uint numDoors) : FcmDevice(), numDoors(numDoors) {}
```

Also the `initialize()` method must be overridden to perform the specific initialization of the device. This is described in more detail in the following section.

After the initialization, the `run()` method is called to start the run-loop.

Typically, this is done in the main function as follows:

```cpp
int main()
{
    auto device = std::make_unique<MyDevice>();
    device->initialize();
    device->run(); // Will never return.
}
```

Inside the run-loop, the device awaits messages in the message queue and then processes them sequentially.

## Initialization

The base class `FcmDevice` has a virtual method `initialize()` which must be overridden by the derived classes to perform the following initializations:

1. Define the settings.
2. Create handlers.
3. Create components.
4. Connect interfaces.
5. Set log functions.
6. Initialize the created components.

These steps are described in the following sections.

### Define settings

The settings are defined using constants in the derived class. For example the constant `NUM_DOORS` can be defined as follows:

```cpp
constexpr uint NUM_DOORS = 4;
```

This constant can then be added to the settings in the initialization method, as follows:

```cpp
settings["numDoors"] = std::any(numDoors);
```

### Create handlers and components

To be able to create a component, the `createComponent()` method is called. This method is a template method that takes the type of the component as a template parameter together with the `name` and the `settings`.

```cpp
template <class ComponentType, typename... Args>
std::shared_ptr<ComponentType> createComponent(const std::string& name, const FcmSettings& settings)
```

In this method, the following steps are performed:

1. Creates a new instance of the components in which the constructor is called with the specified parameters; the name and the settings.
2. Adds the created component to the list of components.
3. If the component is an `FcmAsyncInterfaceHandler`, it is added to the settings, using the name as the key.
4. Returns the created component.

An example of creating a component is shown below.

```cpp
auto databaseManager = createComponent<FcmFunctionalComponent, FcmSettings>("Database Manager", settings);
```

### Connect interfaces

To connect a specific interface between two components, the `connectInterface()` template method can be used.

```cpp
template <class Interface>
connectInterface<Interface>(FIRST_COMPONENT, SECOND_COMPONENT);
```

Because the component to connect to can only be a functional component, the `FIRST_COMPONENT` and `SECOND_COMPONENT` are checked to be functional components.

### Initialize the created components

The last step of the initialization of the device is to initialize all the created components. This is done by calling the `initializeComponents()` method.

```cpp
void initializeComponents()
```
