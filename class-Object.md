**class Object**<br/>
_aro::Object_

The class Object is the root of the object class hierarchy. Every object class in the ARO Library has class Object as a direct or indirect base class. All object classes, including class Array, inherit the functions of this class.

**Public member functions:**<br/>
`Object()`<br/>
creates a new instance of class Object.

<br/>

`virtual int hashCode()`<br/>
Returns a hash code value for the object. In general:
-	Whenever _hashCode_ is invoked on the same object more than once during an execution of an application, it must consistently return the same integer, provided no information used in equals comparisons on the object is modified.
-	If two objects are equal according to the _equals_ function, then calling the _hashCode_ function on each of the two objects must produce the same value.

<br/>

`virtual RString toString()`<br/>
Returns a string representation of the object. In general, the _toString_ function returns a string that “textually represents” the object. The string should be a concise but informative representation that is easy for a person to understand. It is recommended that most derived classes override this function.

<br/>

`virtual void wait () final`<br/>
Causes current thread to relinquish its lock on the object and wait for another thread to signal it by calling either _notify_ or _notifyAll_ on the same object. This function should only be called by a thread that has locked the object. A thread acquires the lock on an object by executing the body of a _sync_lock_ statement on the object.

Upon being notified, the thread must then reacquire the lock on the object before it can continue execution. Only one thread may hold a lock on an object at any time.

_@throws_ StateException: the current thread does not have a lock on the object

<br/>

`virtual void notify() final`<br/>
notifies a single thread that is waiting that it may actively try to acquire a lock on the object. If there are multiple threads waiting on this object, then one of them is chosen arbitrarily to be notified. This function should only be called by a thread that has locked the object. A thread acquires the lock on an object by executing the body of a _sync_lock_ statement on the object.

The notified thread will not be able to proceed until the current thread relinquishes the lock on this object. Only one thread may hold a lock on an object at any time.

_@throws_ StateException: the current thread does not have a lock on the object

<br/>

`virtual void notifyAll() final`<br/>
notifies all threads waiting that they may actively try to acquire a lock on the object. This function should only be called by a thread that has locked the object. A thread acquires the lock on an object by executing the body of a _sync_lock_ statement on the object.

The notified threads will not be able to proceed until the current thread relinquishes the lock on this object. Only one thread may hold a lock on an object at any time.

_@throws_ StateException: the current thread does not have a lock on the object

<br/>

`virtual RString getType() final`<br/>
Returns a string containing the object’s runtime class name.

<br/>

`virtual bool equals(RObject obj)`<br/>
Determines if this object's value is "equal to" the value of another. In general, the _equals_ function is:
-	reflexive: _x->equals(x)_ should return _true_;
-	symmetric: _x->equals(y)_ should return _true_ if and only if _y->equals(x)_ also returns _true_;
-	transitive: if _x->equals(y)_ returns true and _y->equals(z)_ returns true then	 `x->equals(z)` should return _true_;
-	consistent: multiple invocations of _x->equals(y)_ should consistently return _true_ or consistently return _false_, provided no information used in the _equals_ comparison is changed.

The Object class’ implementation of the _equals_ function returns _true_ if and only if _x_ and _y_ refer to the same object (i.e. _x == y_ evaluates to _true_).

<br/>

**Protected member functions:**<br/>
`virtual void finalize()`<br/>
The _finalize_ function is called by the _ARM facility_ on an object when it determines that there are no more active references to the object within the program. Derived classes may override and implement a _finalize_ member function to release system resources held or to perform other clean-up operations.

The _finalize_ function may take any action, including making this object available again to other threads. The usual purpose of _finalize_, however, is to perform clean-up actions before the object is irrevocably deleted. The finalize function is never invoked more than once for any given object.

Any exception thrown by the _finalize_ function causes the finalization of this object to be halted but is otherwise ignored.

