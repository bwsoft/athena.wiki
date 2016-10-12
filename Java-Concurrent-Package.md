### Content

* [Java _volatile_ Keyword and Atomic Variable] (#volatile)
* [java.lang.ThreadLocal<T>] (#thread_local)
* [java.util.concurrent.BlockingQueue and BlockingDeque] (#blocking_queue)
* [Concurrent Maps and Queues] (#concurrent_queue)

See also:
* [Java concurrency utilities](http://tutorials.jenkov.com/java-util-concurrent/index.html)
* [Java concurrency and multithreading] (http://tutorials.jenkov.com/java-concurrency/index.html)

### Java _volatile_ Keyword and Atomic Variable <a name="volatile"/>

![Computer Memory Architecture](https://github.com/bwsoft/athena/blob/master/Documents/computer-memory-architecture.jpg)

The Java volatile keyword guarantees visibility of changes to variables across threads. By declaring a variable volatile all writes to the variable will be written back to main memory immediately. Also, all reads of the variable will be read directly from main memory. 

Since Java 5 the volatile keyword guarantees more than just the reading from and writing to main memory of variables. Actually, the volatile keyword guarantees this:

* If Thread A writes to a volatile variable and Thread B subsequently reads the same volatile variable, then all variables visible to Thread A before writing the volatile variable, will also be visible to Thread B after it has read the volatile variable.
* The reading and writing instructions of volatile variables cannot be reordered by the JVM (the JVM may reorder instructions for performance reasons as long as the JVM detects no change in program behaviour from the reordering). Instructions before and after can be reordered, but the volatile read or write cannot be mixed with these instructions. Whatever instructions follow a read or write of a volatile variable are guaranteed to happen after the read or write.

These statements require a deeper explanation.

When a thread writes to a volatile variable, then not just the volatile variable itself is written to main memory. Also all other variables changed by the thread before writing to the volatile variable are also flushed to main memory. When a thread reads a volatile variable it will also read all other variables from main memory which were flushed to main memory together with the volatile variable. 

When volatile is used for a reference, volatile only provides guarantees about the reference to the Object that is declared so. The members of that instance don't get synchronized.

The java.util.concurrent.atomic package defines classes that support atomic operations on single variables. All classes have get and set methods that work like reads and writes on volatile variables. That is, a set has a happens-before relationship with any subsequent get on the same variable. The atomic compareAndSet method also has these memory consistency features.

### java.lang.ThreadLocal<T> <a name="thread_local"/>

This class provides thread-local variables. These variables differ from their normal counterparts in that each thread that accesses one (via its get or set method) has its own, independently initialized copy of the variable. ThreadLocal instances are typically private **static fields** in classes that wish to associate state with a thread.

Override initialValue() to define its initial copy. And use get() to access and/or modify the object's member field.

```
public class Demo {
   private final static ThreadLocal<SimpleDateFormat> formatter = new ThreadLocal<> {
       // override
       protected SimpleDateFormat initialValue() {
          return new SimpleDateFormat("yyyyMMdd");
       }
   }

   public String formatDate(Date day) {
      formatter.get().format(day);
   }
}
```

### java.util.concurrent.BlockingQueue and BlockingDeque <a name="blocking_queue"/>

BlockingQueue implementation includes ArrayBlockingQueue, LinkedBlockingQueue, PriorityBlockingQueue (every entry has to implement a comparable interface), SynchronousQueue (each add/put must wait for a removal).

To insert an element at the tail of the queue, use add(E) - add element or throw an exception upon failure, offer(E) or offer(E, long timeout, TimeUnit unit) - add element or returning false if fail, put(E) - add element or wait after the capacity becomes available.

To remove the element, use remove() - retrieves/removes the head of the queue or throws exception if the queue is empty, poll(long waittime) - retrieves/remove the head of the queue, wait till time if necessary, or returns null if this queue is empty upon time expiration. take() - retrieves/removes the head of the queue or wait until available, peek() - retrieves but not removes the head of the queue, returns null if queue is empty, element() - same as peek but throws exception if queue is empty.

BlockingDequeue is double ended queue that can be inserted or retrieved from both ends. All methods are appended with First or Last. Its known implementation is LinkedBlockingDeque.

### Concurrent Maps and Queues <a name="concurrent_queue"/>

They provide the thread safe without using lock. It includes

* ConcurrentHashMap (vs Hashtable that is based upon the lock )
* ConcurrentLinkedQueue
* ConcurrentLinkedDequeue - size() method is not a constant time operation. Because of the asynchronous nature of these queues, determining the current number of elements requires a traversal of the elements, and so may report inaccurate results if this collection is modified during traversal.

### java.util.concurrent.CountDownLatch

A CountDownLatch is initiated with a count. One or more threads, typically the main thread, can invoke await() and will be blocked till the count reaches zero. A worker threads invokes countDown(), once its job done, to reduce the count.

CountDownLatch cannot be re-used. Once the count reaches zero, any invoke of await() returns immediately.

[Show demo] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/CountDownLatch.java).  

### java.util.concurrent.CyclicBarrier

A CyclicBarrier allows **a fixed sized party of threads** to wait for each other. It is initiated with the size of the threads and/or a Runnable that is executed upon the barrier is tripped by the last thread entering the barrier. The barrier is tripped when all threads are await().  

A thread upon the invocation of await() will be held. It will be released until threads in the party are all held by await(). It is critical to make sure there are sufficient threads in the thread pool, in case used, to move all threads toward await() concurrently to avoid a deadlock.

CyclicBarrier can be reset() to be re-used. But it is tricky to re-sync the starting point of all threads in the party. If reset() is invoked prematurely while any thread in the party is yet left the barrier, it will result in the BrokenBarrierException.

[Show demo] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/CyclicBarrier.java).

### java.util.concurrent.Future and FutureTask

A Future represents an asynchronous computation. Its return value can be retrieved by get() with a block call or get(long, TimeUnit) with a timeout. Its status can be checked via isCancelled() or isDone(). And its execution can be cancelled via cancel(boolean mayInterruptIfRunning).

[Show demo] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/FutureTaskDemo.java).

### java.util.concurrent.locks.Lock, ReentrantLock, and LockSupport

A ReentrantLock is owned by the thread last successfully locking, but not yet unlocking it. A thread invoking lock will return, successfully acquiring the lock, when the lock is not owned by another thread. The method will return immediately if the current thread already owns the lock. In the meantime, the hold count will be increased by one.

tryLock() acquires the lock if it is not held by another thread and returns immediately with the value true, setting the lock hold count to one. Even when this lock has been set to use a fair ordering policy, a call to tryLock() will immediately acquire the lock if it is available, whether or not other threads are currently waiting for the lock. 

The invocation of unlock() reduces the hold count by one if the current thread is the holder of this lock. If the hold count is now zero then the lock is released. If the current thread is not the holder of this lock then IllegalMonitorStateException is thrown.

ReentrantLock Class provides a constructor that optionally takes a boolean parameter fair. When more than one thread are competing for the same lock, the lock favors granting access to the longest waiting thread. However this is at the cost of the performance. 

In addition to implementing the Lock interface, this class defines methods isLocked and getLockQueueLength, as well as some associated protected access methods that may be useful for instrumentation and monitoring.

Methods park() and unpark(Thread threadToBeUnparked) in LockSupport provide efficient means of blocking and unblocking threads that do not encounter the problems that cause the deprecated methods Thread.suspend and Thread.resume to be unusable for such purposes.

[Show demo] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/Lock.java).

See also:
* [java.util.concurrent.locks.Condition](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/locks/Condition.html).

### java.util.concurrent.Semaphore

A counting semaphore. Conceptually, a semaphore maintains a set of permits. Each **acquire()** blocks if necessary until a permit is available, and then takes it. Each **release()** adds a permit, potentially releasing a blocking acquirer. However, no actual permit objects are used; the Semaphore just keeps a count of the number available and acts accordingly. 

A semaphore initialized to one, and which is used such that it only has at most one permit available, can serve as a mutual exclusion lock. This is more commonly known as a binary semaphore, because it only has two states: one permit available, or zero permits available. When used in this way, the binary semaphore has the property (unlike many Lock implementations), that the "lock" can be released by a thread other than the owner (as semaphores have no notion of ownership). This can be useful in some specialized contexts, such as deadlock recovery. 

It also supports tryAcquire() and other monitoring/control related methods such as getQueuedThreads(), hasQueuedThreads(), availablePermits() etc.

[Show demo] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/Semaphore.java).

### java.util.concurrent.SynchronousQueue

A blocking queue in which each insert operation must wait for a corresponding remove operation by another thread, and vice versa. 

[Show demo] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/SQueue.java).

### java.util.concurrent.ExecutorService

An Executor that provides methods to **manage termination** and methods that can **produce a Future**, via submit() call, for tracking progress of one or more asynchronous tasks. 

A cancellation of the service via the returned Future<?> will result in the CancellationException upon the invocation of get() of the Future<?>.

A shutdownNow() via service will interrupt the underneath threads of the service. 

It is a good practice to terminate a thread by design and avoid any interruption or cancellation. 

Invoke shutdown() of the service otherwise the JVM will keep running.
 
[Show demo] (https://github.com/bwsoft/athena/blob/master/athena/src/main/java/com/bwsoft/athena/misc/ThreadDemo.java).