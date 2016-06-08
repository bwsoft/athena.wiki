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