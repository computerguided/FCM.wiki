## Overview

The following table lists the FCM classes and gives a brief description of each class.

| Class | Reference | Description |
|:-------|:-----------|:-------------|
| `FcmMessage` | [`.h`](../inc/FcmMessage.h), [`.md`](../doc/classes/Messages.md) | Base class for all messages. |
| `FcmInterface` | [`.h`](../inc/FcmMessage.h), [`.md`](../doc/classes/Interfaces.md) | Base class for all interfaces. |
| `FcmDevice` | [`.h`](../inc/FcmDevice.h), [`.md`](../doc/classes/Devices.md) | Base class for all devices. |
| `FcmAsyncInterfaceHandler` | [`.h`](../inc/FcmAsyncInterfaceHandler.h), [`.md`](../doc/classes/AsyncInterfaceHandlers.md) | Base class for all asynchronous interface handlers. |
| `FcmWorkerHandler` | [`.h`](../inc/FcmWorkerHandler.h), [`.md`](../doc/classes/WorkerHandler.md) | Base class for all worker handlers. |
| `FcmBaseComponent` | [`.h`](../inc/FcmBaseComponent.h), [`.md`](../doc/classes/Components.md) | Base class for all components. |
| `FcmFunctionalComponent` | [`.h`](../inc/FcmFunctionalComponent.h), [`.md`](../doc/classes/FunctionalComponent.md) | Base class for all functional components. |
| `FcmMessageQueue` | [`.h`](../inc/FcmMessageQueue.h), [`.md`](../doc/classes/MessageQueue.md) | Message queue (singleton). |
| `FcmTimerHandler` | [`.h`](../inc/FcmTimerHandler.h), [`.md`](../doc/classes/TimerHandler.md) | Timer handler (singleton). |

## Class diagram

The FCM classes are shown in the following UML class diagram.

![Class diagram](https://www.plantuml.com/plantuml/png/VP9FImOX48VlyobaZu52rtYHjpyiTUWG19t5dM99nt0qYEgxrs5fOzJt9CplOUOPzSZ5vL9Z01ySivfzlAE2-TbvXBrsZypk1TKdVBVLXufLHbUEyJh5jqH8HMHp9L_MH2wCY4l-8F_dSUje2PW5yxX6pFteAUNNKNQ3xwlVR0SkMd_PPWSOQlLnQRXH_HxGI9_60VPDflD99Qr_JsFEfbPa9xMsyjL4AgJ7DzHbnUJkl8OI_k83DhGn_tkg2tKuL4Ph0SGaqNEBu8Yqr1X-0000)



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