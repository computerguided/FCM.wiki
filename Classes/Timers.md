_Functional Components can set and cancel timeouts._

## Set timeout

To be able to set timeouts, a Functional Component calls its `setTimeout()` method which returns the timer ID.

```cpp
[[nodiscard]] int setTimeout(FcmTime timeout);
```

Where the `timeout` parameter is the duration of the timer in milliseconds.

The timer ID which can be used to cancel the timer.

## Timeout message

When a timer expires, the `Timeout` message is sent on the `Timer` interface of the Functional Component. By default, the `Timer` interface is added to the list of interfaces when a Functional Component is constructed.

## Cancel timeout

To cancel a running timer, a Functional Component calls its `cancelTimeout()` method, supplying the timer ID as the argument.

```cpp
void cancelTimeout(int timerId);
```

When a Functional Component cancels a timer, it is ensured that the `Timeout` message will not be received, even if the timer has already expired and the `Timeout` message is already in the message queue. This is done to avoid race conditions due to longer processing times.
