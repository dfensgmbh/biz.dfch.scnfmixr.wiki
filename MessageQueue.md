The `MessageQueue` is implemented as a simple publish/notification queue and works as follows:

* `MessageQueue` is a singleton and can be used like this:
  ```
  q = MessageQueue.Factory.get()
  ```

* Each message has a `MessagePriority`; "high" will queue all messages equal or above `MessagePriority.High`; "default" will queue all messages below  MessagePriority.High`.

* All messages derive from `IMessage`. The (abstract) base class is `MessageBase` which implements `MessagePriority.Default`.

* There are 2 type of messages:

    * `ICommand`
    * `INotification`

* For each type there a 3 predefined message classes:

    1. `NotificationHigh`
        Will be queued in the "high" queue.
    1. `NotificationMedium`
        Will be queued in the "default" queue.
    1. `NotificationLow`
        Will be queued in the "default" queue.
    1. `CommandHigh`
        Will be queued in the "high" queue.
    1. `CommandMedium`
        Will be queued in the "default" queue.
    1. `CommandLow`
        Will be queued in the "default" queue.

* `MessageQueue` implements 2 queue priorities internally: "high" and "default". Upon every message dispatch iteration, messages are processed in this order:

  1. Each `INotification` message from "high" (FIFO).
  1. Each `ICommand` message from "high" (FIFO).
  1. Each `INotification` message from "default" (FIFO).
  1. Each `ICommand` message from "default(FIFO).

So, upon every message dispatch, "high" will be processed first and completely, before any "default" messages are processed. Before not all messages are processed, no new iteration of message dispatch will start. 

* All message dispatching is inside a worker thread dispatching all message synchronously. That means, a single message notification handler will block all message processing. It is therefore strongly advised, to off-load longer processing to a separate thread; especially when new message publishing is expected. Because, while inside a message dispatch iteration, no new messages will be dispatched once all existing messages are finished.

* Publish a message:
  ```
  msg = ...
  q = MessageQueue.Factory.get()
  q.publish(msg)
  ```

* Register a message handler for all messages:
  ```
  def _on_message(self, message: MessageBase) -> None:
    # Offload long-running operations to a new thread.
    return

  q = MessageQueue.Factory.get()
  q.register(self._on_message)
  ```

  Now, `_on_message()` will receive all command and notification messages.

* Register a message handler for only a notification messages:
  ```
  def _on_message(self, message: MessageBase) -> None:
    # Offload long-running operations to a new thread.
    return

  q = MessageQueue.Factory.get()
  q.register(self._on_message, lambda e: isinstance(INotification)
  ```

  Now, `_on_message()` will receive only receive `INotification` messages.

* Registering the same message handler twice (even with a different `predicate`, will have no effect. The message handler is only called once. You have to unregister and re-register to have a new `predicate` take effect.

* Unregistering a message handler:
  ```
  q = MessageQueue.Factory.get()
  q.undregister(self._on_message)
  ```

  Now, `_on_message()` is not called upon messages any more.

* Defining a notification message:
  ```
  class ArbitraryMediumNotification(NotificationMedium):
    """An arbitrary notification message with MessagePriority.MEDIUM."""
  ```

* Defining a command message with a value:
  ```
  class ArbitraryHighCommand(CommandHigh):
    """An arbitrary command message with MessagePriority.HIGH."""

    value: str

    def __init(self, value: str):
      super().__init__()
  ```

  Note: you **have to** create a ctor and call `super().__init__()` to pass values into the class and retain message priority.