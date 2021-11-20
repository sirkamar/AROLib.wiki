**class ThreadException**<br/>
_aro::Object_ **&lt;** _aro::Exception_ **&lt;** _aro::ThreadException_

A ThreadException is thrown to indicate that a thread has attempted to wait on an object's lock or to notify other threads waiting on an object's lock without owning the specified lock.

**Public member functions:**<br/>
`ThreadException()`<br/>
creates a new ThreadException with a default message

<br/>

`ThreadException(RString msg)`<br/>
creates a new ThreadException with a specified message
