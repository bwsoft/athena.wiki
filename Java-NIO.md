See also

[Java NIO FileChannel] (http://tutorials.jenkov.com/java-nio/file-channel.html).

### java.nio.channles.Selector, SelectionKey, and SelectableChannel

Known SelectableChannels are DatagramChannel, Pipe.SinkChannel, Pipe.SourceChannel, ServerSocketChannel, SocketChannel.

**Usage:**

A selector may be created by invoking the open() method of the class. It collects the update of a interest set of a SelectableChannel. The interest set is registered with the selector by invoking the register(Selector sel, int ops, Object att) call of the SelectableChannel. The registered interest set can be removed/cancelled from the selector via the cancel() call of the returned SelectionKey during the registration. The set will also be removed by closing the underneath SlectableChannel. SelectionKey also provides the current status of the SelectableChannel including its underneath SelectableChannel by channel() call. 

The select() operation returns the update of the interest set. 

**select()**

During each selection operation, keys may be added to and removed from a selector's selected-key set and may be removed from its key and cancelled-key sets. Selection is performed by the select(), select(long), and selectNow() methods, and involves three steps:

1. Each key in the cancelled-key set is removed from each key set of which it is a member, and its channel is deregistered. This step leaves the cancelled-key set empty.
2. The underlying operating system is queried for an update as to the readiness of each remaining channel to perform any of the operations identified by its key's interest set as of the moment that the selection operation began. For a channel that is ready for at least one such operation, one of the following two actions is performed:

  * If the channel's key is not already in the selected-key set then it is added to that set and its ready-operation set is modified to identify exactly those operations for which the channel is now reported to be ready. Any readiness information previously recorded in the ready set is discarded.
  * Otherwise the channel's key is already in the selected-key set, so its ready-operation set is modified to identify any new operations for which the channel is reported to be ready. Any readiness information previously recorded in the ready set is preserved; in other words, the ready set returned by the underlying system is bitwise-disjoined into the key's current ready set.

If any keys were added to the cancelled-key set while step (2) was in progress then they are processed as in step (1).

**Concurrency**

Selectors are themselves safe for use by multiple concurrent threads; their key sets, however, are not.

The selection operations synchronize on the selector itself, on the key set, and on the selected-key set, in that order. They also synchronize on the cancelled-key set during steps (1) and (3) above.

Changes made to the interest sets of a selector's keys while a selection operation is in progress have no effect upon that operation; they will be seen by the next selection operation.

Keys may be cancelled and channels may be closed at any time. Hence the presence of a key in one or more of a selector's key sets does not imply that the key is valid or that its channel is open. Application code should be careful to synchronize and check these conditions as necessary if there is any possibility that another thread will cancel a key or close a channel.

A thread blocked in one of the select() or select(long) methods may be interrupted by some other thread in one of three ways:

* By invoking the selector's wakeup method,
* By invoking the selector's close method, or
* By invoking the blocked thread's interrupt method, in which case its interrupt status will be set and the selector's wakeup method will be invoked.

The close method synchronizes on the selector and all three key sets in the same order as in a selection operation. 

Sample, [NIOSelector] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/nio/NIOSelector.java), contains a ready to use selector. It needs to be constructed and started. It uses two threads. One is the selector thread. It invokes the registered Consumer<SelectionKey>() upon the readiness of the selected events. The  other is a registration thread to register an interest set of a SelectableChannel.