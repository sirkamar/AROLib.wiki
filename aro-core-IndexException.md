# class IndexException

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::IndexException_

using RIndexException = Ref&lt;IndexException&gt;

## <!-- horizontal separator -->

class **`IndexException`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Exception`](aro-core-Exception)**

An `IndexException` is an exception thrown for the purpose of indicating
an attempt to access an invalid index (i.e. subscript) of an indexed
object, such as an Array, a List or a String.

## Public Constructors

### **IndexException()**

constructs a newly allocated instance of `IndexException` with a
default message

### **IndexException(int index)**

constructs a newly allocated instance of `IndexException` for a
specified index

### **IndexException([RString](aro-core-String) msg)**

constructs a newly allocated instance of `IndexException` with a
specified message

### **IndexException([RString](aro-core-String) msg, int index)**

constructs a newly allocated instance of `IndexException` with a
specified message for a specified index
