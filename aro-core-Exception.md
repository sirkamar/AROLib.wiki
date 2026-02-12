# class Exception

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Exception_

using RException = Ref&lt;Exception&gt;

## <!-- horizontal separator -->

class **`Exception`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-core-Object)**

An `Exception` is a notification message that is thrown
(i.e. generated) to indicate error conditions that occur while
the program is executing, that a reasonable program might want
to be able catch and handle.

The class `Exception` is the root of the ARO Library's exception
class heirarchy.

See the **_@Throws_** notation in function specifications for
class member functions that throw exceptions.

## Public Constructors

### **Exception()**

constructs a newly allocated instance of `Exception` with a default
message

### **Exception([RString](aro-core-String) msg)**

constructs a newly allocated instance of `Exception` with a specified
message

## Public Member Functions

### **virtual [RString](aro-core-String) toString()**

returns a String containing the exception type and message.

**_@Overrides_** [toString](aro-core-Object#virtual-rstring-tostring) in class [Object](aro-core-Object)

### **virtual [RString](aro-core-String) getMessage()**

returns a String containing the exception message

### **virtual void printException()**

prints the exception details to the standard err stream

### **virtual void printException(io::RPrintStream s)**

prints the exception details via the specified PrintStream

### **virtual void printException(io::RPrintWriter w)**

prints the exception details via the specified PrintWriter
