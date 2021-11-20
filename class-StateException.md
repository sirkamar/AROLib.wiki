**class StateException**<br/>
_aro::Object_ **&lt;** _aro::Exception_ **&lt;** _aro::StateException_

A StateException signals that a function has been invoked at an illegal or inappropriate time, e.g. invoking the remove function on an empty list.

**Public member functions:**<br/>
`StateException()`<br/>
creates a new StateException with a default message

<br/>

`StateException(RString msg)`<br/>
creates a new StateException with a specified message
