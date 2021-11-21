**class Thread**<br/>
_aro::Object_ **&lt;-** _aro::Thread_<br/>
Implements interfaces: aro::Runnable

A Thread instance is a thread of execution in a program.

**Public member functions:**<br/>
`static RThread currentThread()`<br/>
Returns a reference to the currently executing thread object.

<br/>

`static void sleep(long millis)`<br/>
Causes the currently executing thread to sleep (temporarily cease execution) for the specified number of milliseconds. The thread does not lose ownership of any monitors.

_@throws_ ArgumentException: if the value of millis is negative.

<br/>

`Thread()`<br/>
Allocates a new Thread object with a generated name.

<br/>

`Thread(RString name)`<br/>
Allocates a new Thread object with a specified name.

<br/>

`Thread(RRunnable target)`<br/>
Allocates a new Thread object with a specified runnable target and a generated name.

<br/>

`Thread(RRunnable target, RString name)`<br/>
Allocates a new Thread object with a specified runnable target and name.

<br/>

`void start()`<br/>
Causes this thread to begin execution. The run member function will be called by the newly executing thread. It is never legal to start a thread more than once. In particular, a thread may not be restarted once it has completed execution.

_@throws_ StateException: if the thread was already started.

<br/>

`void run()`<br/>
If this thread was constructed using a separate Runnable object, then that Runnable object's _run_ member function is called; otherwise, this function does nothing and returns. Derived classes of Thread should override this method.

<br/>

`void setPriority(int priority) final`<br/>
Changes the priority of this thread.

_@throws_ ArgumentException: If the priority is not in the range MIN_PRIORITY to MAX_PRIORITY.

<br/>

`int getPriority() final`<br/>
Returns this thread's priority.

<br/>

`void setName(RString name) final`<br/>
Changes the name of this thread to be equal to the argument _name_.

<br/>

`RString getName() final`<br/>
Returns this thread's name.

<br/>

`void join() final`<br/>
Waits for this thread to die.

<br/>

`RString toString()`<br/>
Returns a string representation of this thread.

<br/>

`bool isJoinable() final`<br/>
Indicates if a thread is joinable.

<br/>

`bool isRunning() final`<br/>
Indicates if a thread is currently running, i.e. it run member function is being actively executed.

<br/>

**Protected member functions:**<br/>
`void finalize()`<br/>
This method is called by the system to give a Thread a chance to clean up before it actually exits.
