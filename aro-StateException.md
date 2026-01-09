# class StateException

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::StateException_

A StateException signals that a function has been invoked at an illegal or inappropriate time, e.g. invoking the remove function on an empty list.

## Public member functions

### `StateException()`

creates a new StateException with a default message

### `StateException(RString msg)`

creates a new StateException with a specified message
