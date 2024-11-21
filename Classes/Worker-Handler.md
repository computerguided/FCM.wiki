_The abstract `FcmWorkerHandler` class is a subclass of the `FcmAsyncInterfaceHandler` and can be used to implement worker threads. It provides a simple framework to implement long-running tasks without blocking the main thread. This is particularly useful for running complex algorithms that may take significant time to complete._

## Methods

The `FcmWorkerHandler` class provides the following methods that can be called by the user:

| Method | Description |
| --- | --- |
| [`start()`](#starting) | Starts the worker thread. |
| [`cancel()`](#cancelling) | Requests that the worker thread be canceled. |

The `FcmWorkerHandler` class is an abstract class, and as such provides the following methods that must be overridden by the subclass:

| Method | Description |
| --- | --- |
| [`FcmWorkerHandler()`](#constructor) | Constructor. |
| [`initialize()`](#initialization) | Initializes the worker handler. |
| [`run()`](#running) | The main function to be executed by the worker thread. |
| [`prepareFinishedMessage()`](#finishing) | Prepares the "finished" message to be sent upon completion. |

In the following sections, we will discuss each of these methods in more detail.


## Constructor

The constructor is used to initialize the worker handler. If the subclass does not define its own constructor, the constructor of the `FcmAsyncInterfaceHandler` is used.

```cpp
WorkerHandler(const std::string& nameParam,
                 const FcmSettings& settingsParam = {}) :
    FcmAsyncInterfaceHandler(nameParam, settingsParam) {}
```

## Starting

To start the (subclass of the) `FcmWorkerHandler`, the `start()` method must be called, which creates a new thread and invokes the `run()` method, which must be **overridden by the subclass** to define the specific task to be performed.

This method returns `true` if the worker successfully starts, or `false` if it is already running.

```cpp
bool start();
```

## Cancelling

A running worker handler can also be canceled using the `cancel()` method, which sets the `cancelRequested` flag and waits for the worker thread to finish.

As will be described further below, for this to work, the `run()` method should regularly check the `cancelRequested` flag to determine whether to stop. 

Note that if the `WorkerHandler` never has to be canceled - for example, if it is performing a simple task that cannot be interrupted - the `cancelRequested` flag can be ignored.

Note that the `cancel()` method guarantees that the "finished" message will not be sent if the worker is canceled. This is accomplished by removing any already sent "finished" message from the queue, thereby avoiding race conditions.

## Running

The `WorkerHandler` will continue executing until the `run()` method completes. The subclass must implement this method, which is typically structured as a loop that checks the `cancelRequested` flag if cancellation is required.

```cpp
while (!cancelRequested)
{
    // Perform work
}
```

In standard C++, there is no built-in method to forcefully terminate a running thread, as doing so can lead to significant issues. Instead, the `WorkerHandler` relies on this cooperative cancellation mechanism.

## Finishing

The worker will continue executing until the `run()` method completes. Upon completion, the `prepareFinishedMessage()` method is called to prepare a "finished" message, which is then sent to the message queue. 

In the subclass, the `prepareFinishedMessage()` method must be overridden to define the specifics of the "finished" message. This method returns a `std::shared_ptr<FcmMessage>`, which is then sent to the message queue. For example:

```cpp
std::shared_ptr<FcmMessage> SomeWorkerHandler::prepareFinishedMessage()
{
    auto finishedMessage = std::make_shared<SomeInterface::SomeMessage>();
    /*
     * Fill in the message fields as needed
     */
    return finishedMessage;
}
```