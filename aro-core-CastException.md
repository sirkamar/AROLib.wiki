# class CastException

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::CastException_

using RCastException = Ref&lt;CastException&gt;

## <!-- horizontal separator -->

class **`CastException`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Exception`](aro-core-Exception)**

A `CastException` is thrown to indicate that an invalid type cast was attempted, or an unexpected class type object was passed to generic function.

## Public Constructors

### **CastException()**

constructs a newly allocated instance of `CastException` with a default message

### **CastException([RString](aro-core-String) msg)**

constructs a newly allocated instance of `CastException` with a specified message
