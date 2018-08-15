
(Mutex vs semaphore( vs (synchronized vs thread pool)

Mutex - type of semaphore allowing only one thread to access the block of code

semaphore allows multiple threads depending on the input argument to access the block of code

synchronized allows only one thread to access it. Difference with mutex if the running thread goes to sleep, another thread can access the block of code. In mutex, only the thread which acquired the lock needs to release it before any other thread an access the block.

Semaphore is similar to a limited thread pool, but the thread who acquired the lock need to release the lock for another thread to aacquire it.

So, in normal threads, synchronized or thread pool does guarantee that one thread will only access the block of code, but releases the lock automatically, once the running thread goes to sleep. Mutex/semaphore solves the problem by explicitly acquiring and releasing lock, so if a running thread goes to sleep without releasing the lock, no other thread can access the block of code.

