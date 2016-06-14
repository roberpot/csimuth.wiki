# Welcome to csimuth Wiki!
## What is csimuth?
csimuth is a c++ library to apply multithreading on your projects on an easy way. It uses objects to wrap system calls directly.
For now, you can use it on linux and windows (with mingw). Support to vs incoming!
## Technical considerations
csimuth is needs c++11 standard.
If you plan to use it, take in mind is licensed LGPL. You can use it on closed source if is dinamically linked, but if you want to statically link, LGPL force you to open your code. For details, here is the [license](https://github.com/roberpot/csimuth/blob/master/LICENSE)
# Getting started
csimuth includes 3 classes: Mutexes, Condition variables and Threads.

Take in mind that all instances of this classes *can not be copied or asigned* (no copy constructor or operator= available).
## Mutexes
You can create a mutex simply creating a Mutex object. A Mutex object has 3 methods:
* lock: The thread wait until the mutex is available. When return from the call, the thread has the ownership of the mutex.
* trylock: The thread do not wait until the mutex is available. If can get the ownership of the mutex return true. Return false if can not get the ownership of the mutex, return false.
* unlock: Release the mutex.

## Condition variables:
You can create a condition variable creating a ConditionVariable. You do not have to create a Mutex to asoc with the condition variable. This class do it for you. A condition variable has 4 methods:
* lock: Locks the associated mutex.
* unlock: Unlocks the associated mutex.
* wait: Unlocks the associated mutex and make the thread waits for a signal. When returning from the call, the mutex is locked for the calling thread.
* signal: Signal a thread waiting for this condition variable.

## Threads:
To create a thread, you can inherit the Thread class. Thread class has 4 public methods:
* run: You have to override this method on your threads. This method is the main thread work. Never ever call it directly.
* start: Calling this method makes run the "run" method on a another thread.
* stop: Stops the thread without wait it to stop properly.
* join: Waits the thread to stops properly.
