The Functional Components Method (FCM) is a comprehensive approach for developing embedded software. By adopting FCM, developers can build systems that are easier to debug, test, and extend, ultimately resulting in more robust and flexible applications.

FCM emphasizes modularity, reusability, and efficient communication between distinct functional units, called _components_, which fall into two categories:
* **Functional components** implement a specific function and reside in a specific state.
* **Interface handlers** capture asynchronous events and convert these into synchronous messages.

It uses a structured framework that enables the creation of a _device_, which is a collection of components and handlers working together to perform a specific function.

A device includes a message queue, a timer handler, state transition tables, and handlers, aiming to create scalable and maintainable software architectures.

The key ideas are to structure the software in a way that:
* makes it easier to understand, test, and extend.
* supports the six best practices of software engineering by promoting modularity, clear definitions, visual modeling, and structured communication.
* makes operation deterministic by shielding asynchronous operations from the rest of the system.

FCM supports the [_six best practices of software engineering_](https://github.com/computerguided/FCM/wiki/Software-engineering-using-FCM) by promoting modularity, clear definitions, visual modeling, and structured communication.

FCM can be used to specify the software for a device, as explained in the ["FCM Specification Guide"](./doc/FcmSpecificationGuide.md). The concept of _functional components_ is introduced in FCM, with details on deriving a functional component from its role and behavior covered in the ["Designing Components"](./doc/DesigningComponents.md) document.

For an example, see the ["Doors Controlling System"](https://github.com/computerguided/FCM-example).

As a structured method, FCM allows for generating parts of the documentation and code. The [FCM Tools](https://github.com/computerguided/fcm-tools) repository provides tools for this purpose.

For a discussion of FCM from both critics and proponents, see the ["Discussion"](./FCM-discussion.md) section.

## Functional Component

The `FcmFunctionalComponent` is the base class for all functional components in the system. It facilitates data and event exchange between components using connected interfaces, which can receive and send messages. It also features a finite-state machine to define component behavior.

More details can be found in ["Functional Component"](./doc/classes/FunctionalComponent.md).

## Asynchronous Interface Handler

The `FcmAsyncInterfaceHandler` provides a way to handle asynchronous interfaces synchronously. It has one or more interfaces that can send messages, but not receive them, and it does not include a state machine.

Functional Components often reference this handler to initiate non-blocking asynchronous operations. The handler can send a message back when the operation is completed.

Details are available in ["Asynchronous Interface Handler"](./doc/classes/AsyncInterfaceHandler.md).

## Worker Handler

The `FcmWorkerHandler` handles worker threads, with one or more interfaces for sending messages. It does not receive messages or include a state machine.

This handler is used to implement long-running tasks in separate threads. The task is implemented in the `run()` method and can be canceled using the `cancel()` method.

More details are in ["Worker Handler"](./doc/classes/WorkerHandler.md).

## Base Component

The `FcmBaseComponent` is the base class for `FcmFunctionalComponent` and `FcmAsyncInterfaceHandler`. It includes basic attributes common to both classes, such as name, settings, connected interfaces, and a message queue. The base class also provides methods for interface connection, message sending, and accessing settings.

More details are in ["Base Component"](./doc/classes/BaseComponent.md).

## Device

A device is a collection of components and handlers working together to perform a specific function. It serves as the top-level entity, responsible for creating and managing components and handlers. A device can be a physical entity (e.g., a network node) or a software entity (e.g., an application or service).

The `FcmDevice` class provides methods to create, connect, and manage components and handlers. It also has a message queue for communication between components.

More details are in ["Device"](./doc/classes/Device.md).

## Interfaces

Components and handlers use interfaces to exchange data and events. An interface is defined by a set of messages, typically in its own header file.

More details are in ["Interfaces"](./doc/classes/Interfaces.md).

## Messages

Messages are data structures used to send data and events between components and handlers. Each message is identified by a name and sent to a receiver via an interface.

More details are in ["Messages"](./doc/classes/Messages.md).

## Message Queue

The message queue is a thread-safe resource created when a device is instantiated. It is used by all components and handlers for message exchange.

More details are in ["Message Queue"](./doc/classes/MessageQueue.md).

## State Transition Table

The state transition table defines component behavior by listing states, events, and the corresponding actions for state transitions.

More details are in ["State Transition Table"](./doc/classes/StateTransitionTable.md).

## Timer Handler

The `FcmTimerHandler` provides a controlled way to manage timers. It has an interface to send messages, but not receive them, and does not include a state machine. The timer handler is implemented as a singleton in the `FcmDevice`.

More details are in ["Timer Handler"](./doc/classes/TimerHandler.md).

## Examples

Several examples are available in the ["Examples"](./doc/Examples.md) section:

- [Add a state transition](https://github.com/computerguided/FCM/wiki/Adding-a-state-transition)
- [Accessing last received message](https://github.com/computerguided/FCM/wiki/Accessing-last-received-message)
- [Replacing if-statements](https://github.com/computerguided/FCM/wiki/Replacing-if-statements)
- [Resending messages](https://github.com/computerguided/FCM/wiki/Resending-messages)
- [Multiple state transition](https://github.com/computerguided/FCM/wiki/Multiple-state-transition)
- [Creating loops](https://github.com/computerguided/FCM/wiki/Creating-loops)
- [Interface multiplication](https://github.com/computerguided/FCM/wiki/Interface-multiplication)
- [Using the timer](https://github.com/computerguided/FCM/wiki/Timers)
- [Handling switch statements](https://github.com/computerguided/FCM/wiki/Handling-switch-statements)


