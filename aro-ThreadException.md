# class ThreadException

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::ThreadException_

A ThreadException is thrown to indicate that a thread has attempted to wait on an object's lock or to notify other threads waiting on an object's lock without owning the specified lock.

## Public member functions

### `ThreadException()`

creates a new ThreadException with a default message

### `ThreadException(RString msg)`

creates a new ThreadException with a specified message
