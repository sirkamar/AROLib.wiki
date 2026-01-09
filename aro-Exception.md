# class Exception

_aro::Object_ **&lt;-** _aro::Exception_

Exceptions are messages that are thrown (i.e. generated) if an error occurs while the program is executing. (See the _@throws_ notation for member functions of classes that throw exceptions.)

## Public member functions

### `Exception()`

creates a new Exception with a default message

### `Exception(RString msg)`

creates a new Exception with a specified message

### `virtual RString toString()`

returns a String containing the exception type and message.

_@overrides_ class Object

### `virtual RString getMessage()`

returns a String containing the exception message

### `virtual RString printException()`

prints the exception details to the standard err stream

### `virtual RString printException(io::RPrintStream s)`

prints the exception details via the specified PrintStream

### `virtual RString printException(io::RPrintWriter w)`

prints the exception details via the specified PrintWriter
