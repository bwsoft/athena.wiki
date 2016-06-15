### Content

* [IO vs NIO] (#io_vs_nio)
* [Buffer] (#buffer)
* [NIO scatters and gathers] (#scatter_gather)
* [FileChannel and FileLock] (#filechannel)
* [Memory Mapped File] (#memorymappedfile)
* [Files, FileSystem, FileSystems, WatchService] (#filesystem)
* [Pipe] (#pipe)
* [Selector, SelectionKey, and SelectableChannel] (#selector)

See also

[Java NIO FileChannel] (http://tutorials.jenkov.com/java-nio/file-channel.html).

<a name="io_vs_nio"/>
### IO vs NIO

IO | NIO
--- | ---
Stream oriented | Buffer oriented
Blocking IO | Non blocking IO
 | Selectors

<a name="buffer"/>
### java.nio.Buffer 

Direct Known Subclasses: ByteBuffer, CharBuffer, DoubleBuffer, FloatBuffer, IntBuffer, LongBuffer, ShortBuffer 

A buffer is a linear, finite sequence of elements of a specific **primitive** type. Aside from its content, the essential properties of a buffer are its capacity, limit, and position:

* A buffer's capacity is the number of elements it contains. The capacity of a buffer is never negative and never changes.
* A buffer's limit is the index of the first element that should not be read or written. A buffer's limit is never negative and is never greater than its capacity. In write mode the limit of a Buffer is the limit of how much data you can write into the buffer. In write mode the limit is equal to the capacity of the Buffer. When flipping the Buffer into read mode, limit means the limit of how much data you can read from the data. Therefore, when flipping a Buffer into read mode, limit is set to write position of the write mode. In other words, you can read as many bytes as were written (limit is set to the number of bytes written, which is marked by position).
* A buffer's position is the index of the next element to be read or written. A buffer's position is never negative and is never greater than its limit.

**Clearing, flipping, and rewinding**

* clear(): The position is set to zero, the limit is set to the capacity, and the mark is discarded. Buffer is ready for writing again. 
* flip(): The limit is set to the current position and then the position is set to zero. If the mark is defined then it is discarded. Buffer is ready to be read from the last write operations. 
* rewind() makes a buffer ready for re-reading the data that it already contains. The position is set to zero and the mark is discarded. 

**Marking and resetting**

A buffer's mark() is the index to which its position will be reset when the reset method is invoked. The mark is not always defined, but when it is defined it is never negative and is never greater than the position. If the mark is defined then it is discarded when the position or the limit is adjusted to a value smaller than the mark. If the mark is not defined then invoking the reset method causes an InvalidMarkException to be thrown. 

**limit, position, remaining**

limit(int newLimit) and position(int newPosition) to manually adjust the limit and position of the Buffer. limit() and position() to report the current limit and position. 

public final int remaining() returns the number of elements between the current position and the limit. 

**ByteBuffer**

It is created by allocate(int capacity) or allocateDirect(int capacity). Given a direct byte buffer, the Java virtual machine will make a best effort to perform native I/O operations directly upon it. That is, it will attempt to avoid copying the buffer's content to (or from) an intermediate buffer before (or after) each invocation of one of the underlying operating system's native I/O operations. A direct buffer has somewhat higher allocation and deallocation costs than non-direct buffers. The contents of direct buffers may reside outside of the normal garbage-collected heap, and so their impact upon the memory footprint of an application might not be obvious. A direct byte buffer may also be created by mapping a region of a file directly into memory.

* _public ByteBuffer get(byte[] dst, int offset, int length)_ transfers bytes from this buffer into the given destination array. If length > remaining(), then no bytes are transferred and a BufferUnderflowException is thrown. Otherwise, this method copies length bytes from this buffer into the given array, starting at the current position of this buffer and at the given offset in the array. The position of this buffer is then incremented by length.
* _public ByteBuffer put(byte[] src, int offset, int length)_ transfers bytes into this buffer from the given source array. If length > remaining(), then no bytes are transferred and a BufferOverflowException is thrown. Otherwise, this method copies length bytes from the given array into this buffer, starting at the given offset in the array and at the current position of this buffer. The position of this buffer is then incremented by length. 
* Other get`Primitive`() or put`Primitive`().
* _public abstract ByteBuffer compact()_: The bytes between the buffer's current position and its limit, if any, are copied to the beginning of the buffer. The buffer's position is then set to n+1 and its limit is set to its capacity. The mark, if defined, is discarded. 
* _public abstract ByteBuffer slice()_ creates a new byte buffer whose content is a shared subsequence of this buffer's content. The content of the new buffer will start at this buffer's current position. Changes to this buffer's content will be visible in the new buffer, and vice versa; the two buffers' position, limit, and mark values will be independent. The new buffer's position will be zero, its capacity and its limit will be the number of bytes remaining in this buffer, and its mark will be undefined. 
* _public abstract ByteBuffer duplicate()_ creates a new byte buffer that shares this buffer's content. The content of the new buffer will be that of this buffer. Changes to this buffer's content will be visible in the new buffer, and vice versa; the two buffers' position, limit, and mark values will be independent. The new buffer's capacity, limit, position, and mark values will be identical to those of this buffer. 

<a name="scatter_gather"/>
### NIO scatters and gathers

A scattering read reads data from a single channel into multiple buffers. Here is an illustration of that principle:

    ByteBuffer header = ByteBuffer.allocate(128);
    ByteBuffer body = ByteBuffer.allocate(1024);
    ByteBuffer[] bufferArray = { header, body };
    channel.read(bufferArray);

A gathering write writes data from multiple buffers into a single channel. Here is an illustration of that principle:

    ByteBuffer header = ByteBuffer.allocate(128);
    ByteBuffer body = ByteBuffer.allocate(1024);
    //write data into buffers
    ByteBuffer[] bufferArray = { header, body };
    channel.write(bufferArray);

<a name="filechannel"/>
### java.nio.channels.FileChannel, FileLock

In addition to the familiar read, write, and close operations of byte channels, FileChannel defines the following file-specific operations:

* Bytes may be read or written at an absolute position in a file in a way that does not affect the channel's current position.
* A region of a file may be mapped directly into memory by _public abstract MappedByteBuffer map(FileChannel.MapMode mode, long position, long size) throws IOException_, for large files this is often much more efficient than invoking the usual read or write methods.
* Updates made to a file may be forced out to the underlying storage device, ensuring that data are not lost in the event of a system crash.
* Bytes can be transferred from a file, transferFrom(), to some other channel, and vice versa using transferTo(), in a way that can be optimized by many operating systems into a very fast transfer directly to or from the filesystem cache.
* A region of a file may be locked against access by other programs by public abstract FileLock lock(long position, long size, boolean shared) throws IOException or corresponding tryLock(). Its implementation depends upon the operating system. It is only useful among different processes. In the same JVM, an OverlappingFileLockException will be thrown if a lock that overlaps the requested region is already held by this Java virtual machine, or if another thread is already blocked in this method and is attempting to lock an overlapping region.

File channels are safe for use by multiple concurrent threads.  Only one operation that involves the channel's position or can change its file's size may be in progress at any given time; attempts to initiate a second such operation while the first is still in progress will block until the first operation completes.

<a name="memorymappedfile"/>
**Design memory mapped file (distributed)**

* Open a file for random access (RandomAccessFile file = new RandomAccessFile(dataFilename, rw))
* Obtain memory mapped handle, MappedByteBuffer, by mapping this file (buffer =file.getChannel().map(FileChannel.MapMode.READ_WRITE, 0, mappedSize))
* Memory mapped file is owned by one application for RW. No other application can change its content.
* Data sync/distribution is based upon network based application-to- application communication

[FileLockDemo] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/FileLockDemo.java) demonstrates how to lock file for haring read and exclusive write. The design is to make sure every read will obtain some content and hence the write process truncates the file only after it obtains the exclusive lock.

<a name="filesystem"/>
### java.nio.file.Files, FileSystem, and FileSystems

Files class consists exclusively of static methods that operate on files, directories, or other types of files including copy(), move(), delete(), createDirectory() ...

A FileSystem is the factory for several types of objects:

* The getPath method converts a system dependent path string, returning a Path object that may be used to locate and access a file.
* The getPathMatcher method is used to create a PathMatcher that performs match operations on paths.
* The getFileStores method returns an iterator over the underlying file-stores.
* The getUserPrincipalLookupService method returns the UserPrincipalLookupService to lookup users or groups by name.
* The newWatchService method creates a WatchService that may be used to watch objects for changes and events.

See [Demo] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/WatchServiceDemo.java).

<a name="pipe"/>
### Java NIO pipe

A Java NIO Pipe is a one-way data connection between two threads. A Pipe has a source channel and a sink channel. You write data to the sink channel. This data can then be read from the source channel.

    Pipe pipe = Pipe.open();

You write to a SinkChannel by calling its write() method from one thread, like this:

    Pipe.SinkChannel sinkChannel = pipe.sink();
    String newData = "New String to write to file..." + System.currentTimeMillis();  
    ByteBuffer buf = ByteBuffer.allocate(48);
    buf.clear();
    buf.put(newData.getBytes());
    buf.flip();
    while(buf.hasRemaining()) {
       sinkChannel.write(buf);
    }

To read from a Pipe you need to access the source channel from a thread. Here is how that is done:

    Pipe.SourceChannel sourceChannel = pipe.source();
    ByteBuffer buf = ByteBuffer.allocate(48);
    int bytesRead = inChannel.read(buf);

<a name="selector"/>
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