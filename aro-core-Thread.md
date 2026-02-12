# class Thread

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Thread_

**Implements interfaces:**  
aro::Runnable

using RThread = Ref&lt;Thread&gt;

## <!-- horizontal separator -->

class **`Thread`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-core-Object)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Runnable`](aro-core-Runnable)**

A `Thread` instance is a thread of execution in a program.

## Public Constructors

### **Thread()**

constructs a newly allocated instance of a `Thread` object
with a generated name.

### **Thread([RString](aro-core-String) name)**

constructs a newly allocated instance of a `Thread` object
with a specified name.

### **Thread([RRunnable](aro-core-Runnable) target)**

constructs a newly allocated instance of a `Thread` object
with a specified runnable target and a generated name.

### **Thread([RRunnable](aro-core-Runnable) target, [RString](aro-core-String) name)**

constructs a newly allocated instance of a `Thread` object
with a specified runnable target and name.

## Public Member Functions

### **static [RThread](aro-core-Thread) currentThread()**

Returns a reference to the currently executing `Thread` instance.

### **static void sleep(vlong millis)**

Causes the currently executing thread to sleep (temporarily
cease execution) for the specified number of milliseconds.
The thread does not lose ownership of any monitors.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): if the value of millis is
 negative.

### **void start()**

Causes this thread to begin execution. The run member function
will be called by the newly executing thread. It is never legal
to start a thread more than once. In particular, a thread may
not be restarted once it has completed execution.

**_@Throws_** StateException: if the thread was already started.

### **void run()**

If this thread was constructed using a separate Runnable object,
then that Runnable object's _`run`_ member function is called;
otherwise, this function does nothing and returns. Derived
classes of `Thread` should override this method.

### **void setPriority(vint priority) final**

Changes the priority of this thread.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): If the priority is not in the range MIN_PRIORITY to MAX_PRIORITY.

### **vint getPriority() final**

Returns this thread's priority.

### **void setName([RString](aro-core-String) name) final**

Changes the name of this thread to be equal to the argument
_`name`_.

### **[RString](aro-core-String) getName() final**

Returns this thread's name.

### **void join() final**

Waits for this thread to die.

### **[RString](aro-core-String) toString()**

Returns a string representation of this thread.

**_@Overrides_** [toString](aro-core-Object#virtual-rstring-tostring) in class [Object](aro-core-Object)

### **vbool isJoinable() final**

Indicates if a thread is joinable.

### **vbool isRunning() final**

Indicates if a thread is currently running, i.e. it run member
function is being actively executed.

## Protected Member Functions

### **void finalize()**

This method is called by the system to give a `Thread` a chance
to clean up before it actually exits.
