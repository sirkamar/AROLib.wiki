# class EOFException

namespace [`aro::io`](aro-io)

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::io::IOException_ **&lt;-** _aro::io::EOFException_

using REOFException = Ref&lt;EOFException&gt;

## <!-- horizontal separator -->

class **`EOFException`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Exception`](aro-core-Exception)**

A `EOFException` signals that an attempt read from a stream that has
already reached its end has occurred.

## Public Constructors

### **EOFException()**

constructs a newly allocated instance of `EOFException` with a
default message

### **EOFException([RString](aro-core-String) msg)**

constructs a newly allocated instance of `EOFException` with a
specified message
