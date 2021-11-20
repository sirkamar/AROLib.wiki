**class Exception**<br/>
_aro::Object_ **&lt;-** _aro::Exception_

Exceptions are messages that are thrown (i.e. generated) if an error occurs while the program is executing. (See the _@throws_ notation for member functions of classes that throw exceptions.)

**Public member functions:**<br/>
`Exception()`<br/>
creates a new Exception with a default message

<br/>

`Exception(RString msg)`<br/>
creates a new Exception with a specified message

<br/>

`virtual RString toString()`<br/>
returns a String containing the exception type and message.

_@overrides_ class Object

<br/>

`virtual RString getMessage()`<br/>
returns a String containing the exception message

<br/>

`virtual RString printException()`<br/>
prints the exception details to the standard err stream

<br/>

`virtual RString printException(RPrintStream s)`<br/>
prints the exception details via the specified PrintStream

<br/>

`virtual RString printException(RPrintWriter w)`<br/>
prints the exception details via the specified PrintWriter
