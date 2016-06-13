See also

[Java NIO FileChannel] (http://tutorials.jenkov.com/java-nio/file-channel.html).

### java.nio.channles.Selector, SelectionKey, and SelectableChannel

**Usage:**

A selector may be created by invoking the open() method of the class. It collects the update of a interest set of a SelectableChannel. The interest set is registered with the selector by invoking the register(Selector sel, int ops, Object att) call of the SelectableChannel. The registered interest set can be removed/cancelled from the selector via the cancel() call of the returned SelectionKey during the registration. The set will also be removed by closing the underneath SlectableChannel. SelectionKey also provides the current status of the SelectableChannel including its underneath SelectableChannel by channel() call. 

The select() operation returns the update of the interest set. 

