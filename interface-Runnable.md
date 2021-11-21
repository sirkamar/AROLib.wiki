**interface Runnable**<br/>
_aro::Interface_ **&lt;-** _aro::Runnable_

The Runnable interface should be implemented by any class whose instances are intended to be executed by a thread.

**Public member functions:**<br/>
`virtual void run() = 0`<br/>
If an object instance of a class implementing interface Runnable is used to create a thread, starting the thread causes the object's _run_ member function to be called in that separately executing thread.
