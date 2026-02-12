# class ArgumentException

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::ArgumentException_

using RArgumentException = Ref&lt;ArgumentException&gt;

## <!-- horizontal separator -->

class **`ArgumentException`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Exception`](aro-core-Exception)**

An instance of `ArgumentException` is thrown to indicate that a function was
passed an invalid or unacceptable argument (i.e. parameter).

## Public Constructors

### **ArgumentException()**

constructs a newly allocated `ArgumentException` instance with a default message

### **ArgumentException([RString](aro-core-String) msg)**

constructs a newly allocated `ArgumentException` instance with a specified message
