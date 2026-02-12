# class NullException

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::NullException_

using RNullException = Ref&lt;NullException&gt;

## <!-- horizontal separator -->

class **`NullException`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Exception`](aro-core-Exception)**

A `NullException` is thrown when an attempt is made to use a null
or uninitialized reference in a case where an object instance is
required.

## Public Constructors

### **NullException()**

constructs a newly allocated instance of `NullException` with a
default message

### **NullException([RString](aro-core-String) msg)**

constructs a newly allocated instance of `NullException` with a
specified message
