_For each component, logging can be individually enabled and configured, for example in the initialization of the device._

## Log levels

For the FCM the most important information for debugging and operational monitoring in most cases are the state transitions. Next to that are the other standard logging that can be used during development and operation:
* Info: Informational messages that are not errors, but are useful for operational monitoring.
* Warning: Messages that indicate a potential issue or a condition that might cause problems.
* Error: Messages that indicate an error or an issue that has occurred.
* Debug: Messages that contain detailed information for debugging purposes.
* Transition: Messages that indicate a state transition.

In addition to the above, there is also a fatal level that is used to indicate a critical error or a condition that is critical and requires immediate attention.

## Enabling

To make it possible for the developer to enable and disable logging per component, for each level an optional log callback function is defined that is of the `FcmLogFunction` type.

```cpp
FcmLogFunction logInfoFunction;
FcmLogFunction logWarningFunction;
FcmLogFunction logErrorFunction;
FcmLogFunction logDebugFunction;
FcmLogFunction logTransitionFunction;
FcmLogFunction fatalFunction;
```

The type for the callback functions is defined as a `std::optional` because it does not have to be set for each component or for each log level.

```cpp
using FcmLogFunction = std::optional<std::function<void(const std::string& message)>>;
```

As a simple example, in the implementation of a device, a method can be specified which needs to be called to log the transitions.

```cpp
FcmLogFunction logTransition = [](const std::string& message)
{
    std::cout << message << std::endl;
};
```

This can then be used as the callback for the specific component.

```cpp
component->logTransitionFunction = logTransition;
```

## Logging format

The format of a logging is as follows.

```
<date> <time> - <log level> - <component name> - <message>
```

For example:

```
Thu Nov 21 09:42:58 2024 - INFO - Configuration Database - Event stored: Door 0 is closed
```

## Logging functions

All logging methods are implemented in a similar way.

```cpp
void logError(const std::string& message);
void logWarning(const std::string& message);
void logInfo(const std::string& message);
void logDebug(const std::string& message);
void logTransition(const std::string& message);
void logFatal(const std::string& message);
```

To enable a specific log level for a component, the corresponding callback (as stored in the log-function attributes) as defined for the component must be set in the actual application.

To log a message, in the component's code, the corresponding logging function is called with the message as the argument, for example:

```cpp
logInfo("This is an info message");
```

The message will then be logged with the format defined above, using the component's name and the current time.