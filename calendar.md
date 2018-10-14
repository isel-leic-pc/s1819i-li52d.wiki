## Important dates ##


## Weeks ##

See [Moodle](https://1819.moodle.isel.pt/course/view.php?id=3824) for each class summary.

* W1 - 10/9
  * Course presentation: goals, programme, evaluation, and resources.
  * Concept revision: process, thread, scheduling, concurrent access to shared structures, hazards, synchronisation,   
  * Threads in the JVM: definition, creation, start, interruption, and termination.

* W2 - 17/9
  * Data synchronization and mutual exclusion.
  * Control synchronization and the concept of synchronizers.  
  * Implicit monitors in the JVM.
  * Implementation of a semaphore using monitors: base version, support for timeouts, support for interruptions, atomic acquire of multiple units.
  
* W3 - 24/9
  * The *monitor* concept as a building block to create synchronizers.
    * Hoare semantics - [Monitors: an operating system structuring concept](https://dl.acm.org/citation.cfm?id=361161)
    * Lampson and Redell semantics - [Experience with processes and monitors in Mesa](https://dl.acm.org/citation.cfm?id=358824)  
  * Explicit monitors in the JVM and the concept of condition variable. 
  * Implementation of a semaphore with N-ary operations and a FIFO scheduling policy. 
  * Optimising the semaphore implementation with multiple monitor conditions - _specific notification_ technique.
  * The _delegation of execution_ technique.
  * Implementation of a _manual reset event_ synchronizer using the _delegation of execution_ technique.
  
* W4 - 1/10
  * Implementation of a _reader-writers lock_ using a fair scheduling policy and delegation of execution
  * More examples using _delegation of execution_. 

* W5 - 8/10
  * Monitors in the .NET plaform: classes, methods, and semantics. Examples.
  * Specific notification with .NET monitors.
  * Laboratories.

### Draft Plan ###

* W6 - 15/10
  * The _memory model_ concept and concurrent memory access without locks.
  * The JVM memory model.
  * Volatile variables and atomic types.
  * _Lock-free_ algorithms and techniques: semaphore, stack, queue.

* W7 - 22/10
  * _Lock-free_ algorithms and techniques: continuation.
  * The .NET memory model.
  * _Lock-free_ examples in .NET.

* W8 - 29/10
  * Thread pools: motivation and examples.
  * Asynchronous programming: definition, and motivation.
  * The concept of asynchronous non-blocking IO.  

* W9 - 5/11
  * Asynchronous socket/file programming in the JVM using callbacks and NIO 

* W10 - 12/11
  * The concept of future.
  * Task<T> and TaskCompletionSource<T>
  * The .NET ThreadPool
  * Asynchronous socket/file/HTTP programming in .NET using Task<T> and explicit continuations.

* W11 - 19/11
  * (cont) Asynchronous socket/file/HTTP programming in .NET using Task<T> and explicit continuations.
  * Async methods and the await operator.
  * Usage examples.

* W12 - 26/11
  * Asynchronous coordination and "asynchronizers"

* W13 - 3/12
  * (cont) Asynchronous coordination and "asynchronizers"
  * Paralelization of algorithms and the Task Parallel Library

* W14 - 10/12
  * Paralelization of algorithms and the Task Parallel Library

* W15 - 17/12
  * Laboratories