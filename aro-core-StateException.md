# class StateException

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::StateException_

using RStateException = Ref&lt;StateException&gt;

## <!-- horizontal separator -->

class **`StateException`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Exception`](aro-core-Exception)**

A `StateException` signals that a function has been invoked at
an illegal or inappropriate time, e.g. invoking the _`remove`_
function on an empty list.

## Public Constructors

### **StateException()**

constructs a newly allocated instance of `StateException` with a
default message

### **StateException([RString](aro-core-String) msg)**

constructs a newly allocated instance of `StateException` with a
specified message
