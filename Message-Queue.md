_Messages exchanged between components are stored first in the message queue, which is a first-in, first-out (FIFO) data structure. The following gives some background information on the implementation._

The `FcmMessageQueue` class implements a thread safe message queue.

The message queue is evaluated inside the `run()` method of the device, where the processing is halted when no messages are available.

When a message is added, the waiting run-loop is notified and the message is added to the end of the queue and a timestamp is given to the message to indicate when it was added.

## Resend message

In some cases a message must be resent by a Functional Component in order to simplify the handling. This can be done by calling the `resendMessage()` method.

Circumstances where this is useful are described in "[Resending a message](https://github.com/computerguided/FCM/wiki/Resending-a-messages.md)".
