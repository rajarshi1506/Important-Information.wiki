
Mutex - type of semaphore allowing only one thread to access the block of code

semaphore allows multiple threads depending on the input argument to access the block of code

synchronized allows only one thread to access it. 
Semaphore is similar to a limited thread pool.

So, in normal threads, synchronized or thread pool does guarantee that one thread will only access the block of code, but releases the lock automatically, once the running thread goes to sleep. Mutex/semaphore solves the problem by explicitly acquiring and releasing lock, so if a running thread goes to sleep without releasing the lock, no other thread can access the block of code.

Synchronized vs volatile

volatile can be applied to a variable, which makes the variable to point to memory always and there is no local copy in the thread stack, so this makes a write and read directly to memory. This means a second thread will always have the last updated copy of first thread.
Synchronized is done to limit action on a block of code to multiple threads. So, if a variable is read by two threads at same time and then incremented, they will not increment properly, so synchronization is used to protect write operations from multi threads. So, a second thread will need to wait to read before the first thread completes the increment.

Synchronized vs lock

Synchronized creates a lock for both read and write operations, so even if multiple threads are just trying to read a variable, they will be blocked, so it impacts performance. On the other hand, reentractreadwritelock allows two types of locks - read lock, which lets multiple threads to read at the same and write lock which blocks both read and write trill the lock is released.

Atomic vs synchronized vs volatile

Atomic can be applied on variables that need to be thread safe. The jvm manages the thread safety of these variables internally in the same way as using synchronized keyword. Volatile is not thread safe as there is no lock, so synchronization needs to be added with volatile (double lock checking) to achieve thread safety. Atomic variables can ne used instead, so that we dont have to explicitly declare synchronization for thread safety.

Every object in java has a monitor. Monitor works with mutex or lock and keeps a list of threads waiting for acquiring access to that object. By default, threads dont need to acquire lock to access class or instance variables. By using explicit synchronization or mutex, the monitor uses the lock to provide access to the thread.
