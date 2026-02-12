# interface Runnable

namespace [`aro`](aro)

_aro::Interface_ **&lt;-** _aro::Runnable_

using RRunnable&lt;T&gt; = Ref&lt;Runnable&lt;T&gt;&gt;

## <!-- horizontal separator -->

interface **`Runnable<T>`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Interface`](aro-core-Interface)**  

The `Runnable` interface should be implemented by any class whose
instances are intended to be executed by a thread.

## Public Member Functions

### **virtual void run() = 0**

If an object instance of a class implementing interface `Runnable`
is used to create a thread, starting the thread causes the object's
_`run`_ member function to be called in that separately executing
thread.
