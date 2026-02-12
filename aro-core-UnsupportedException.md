# class UnsupportedException

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::UnsupportedException_

using RUnsupportedException = Ref&lt;UnsupportedException&gt;

## <!-- horizontal separator -->

class **`UnsupportedException`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Exception`](aro-core-Exception)**

An `UnsupportedException` is thrown to indicate that the requested
operation is not supported. This may occur, for example, when a
class does not wish its clients to use certain functions it has
inherited.

## Public Constructors

### **UnsupportedException()**

constructs a newly allocated instance of `UnsupportedException`
with a default message

### **UnsupportedException([RString](aro-core-String) msg)**

constructs a newly allocated instance of `UnsupportedException`
with a specified message
