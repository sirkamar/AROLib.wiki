# class ThreadException

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::ThreadException_

using RThreadException = Ref&lt;ThreadException&gt;

## <!-- horizontal separator -->

class **`ThreadException`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Exception`](aro-core-Exception)**

A `ThreadException` is thrown to indicate that a thread has attempted
to wait on an object's monitor or to notify other threads waiting on
an object's monitor without owning the specified monitor.

## Public Constructors

### **ThreadException()**

constructs a newly allocated instance of `ThreadException` with a
default message

### **ThreadException([RString](aro-core-String) msg)**

constructs a newly allocated instance of `ThreadException` with a
specified message
