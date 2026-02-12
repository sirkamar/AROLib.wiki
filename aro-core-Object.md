# class Object

namespace [`aro`](aro)

_aro::Object_  

using RObject = Ref&lt;Object&gt;

## <!-- horizontal separator -->

class **`Object`**

The class `Object` is the root of the object class hierarchy. Every
object class in the ARO Library has class `Object` as a direct or
indirect base class. All object classes, including `Array`,
inherit the functions of this class.

## Public Constructors

### **Object()**

constructs a new instance of class `Object`.

## Public Member Functions

### **virtual vint hashCode()**

Returns a hash code value for the object. In general:

- Whenever _`hashCode`_ is invoked on the same object more than once
 during an execution of an application, it must consistently return
 the same integer, provided no information used in the _`equals`_
 function comparison on the object is modified.
- If two objects are equal according to the _`equals`_ function, then
 calling the _`hashCode`_ function on each of the two objects must
 produce the same value.

### **virtual [RObject](aro-core-Object) clone()**

Creates and returns a copy of this object. The precise meaning of
"copy" may depend on the class of the object.

The returned object by subclasses should typically be obtained by
calling _`ParentClass::clone()`_, where "ParentClass" is the name
the base class of the current class.

By convention, the object returned by this function should be
independent of this object (which is being cloned). As such, it may
be necessary to modify one or more data members of the object
returned by _`ParentClass::clone()`_ before returning it. This may
involve copying any mutable objects that comprise the internal
"deep structure" of the object being cloned and replacing the
references to these objects with references to the copies. If a class
contains only primitive type data members and/or references to
immutable objects, then it is likely that no data members in the
object returned by _`ParentClass::clone()`_ will need to be modified.

The _`clone`_ member function for class `Object` constructs a newly
allocated instance of a new instance of instance of the class of this
object and initializes all its data members with exactly the value of
the corresponding data members of this object, as if by assignment.
The value of the data members themselves are not cloned. As such,
this function is said to perform a "shallow copy" of this object,
not a "deep copy" operation.

**_Note:_** class `Object` itself does not implement the
[`Cloneable`](aro-core-Cloneable) interface. So calling the clone function
on an instance of class `Object` will result in a thrown exception
at run time.

**_@Throws_** [UnsupportedException](aro-core-UnsupportedException): the
class of the object does not implement the [`Cloneable`](aro-core-Cloneable) interface.

### **virtual [RString](aro-core-String) toString()**

Returns a string representation of the object. In general,
the _`toString`_ function returns a string that "textually
represents" the object. The string should be a concise but
informative representation that is easy for a person to understand.
It is recommended that most derived classes override this function.

### **virtual void wait () final**

Causes current thread to relinquish its lock on the object and wait
for another thread to signal it by calling either _`notify`_ or
_`notifyAll`_ on the same object. This function should only be called
by a thread that has locked the object. A thread acquires the lock on
an object by executing the body of a _`sync_lock`_ statement on the
object.

Upon being notified, the thread must then reacquire the lock on the
object before it can continue execution. Only one thread may hold a
lock on an object at any time.

**_@Throws_** [ThreadException](aro-core-ThreadException): the current
thread does not have a lock on the object

### **virtual void notify() final**

notifies a single thread that is waiting that it may actively try
to acquire a lock on the object. If there are multiple threads
waiting on this object, then one of them is chosen arbitrarily to
be notified. This function should only be called by a thread that
has locked the object. A thread acquires the lock on an object by
executing the body of a _`sync_lock`_ statement on the object.

The notified thread will not be able to proceed until the current
thread relinquishes the lock on this object. Only one thread may
hold a lock on an object at any time.

**_@Throws_** [ThreadException](aro-core-ThreadException): the current
thread does not have a lock on the object

### **virtual void notifyAll() final**

notifies all threads waiting that they may actively try to acquire
a lock on the object. This function should only be called by a thread
that has locked the object. A thread acquires the lock on an object
by executing the body of a _`sync_lock`_ statement on the object.

The notified threads will not be able to proceed until the current
thread relinquishes the lock on this object. Only one thread may
hold a lock on an object at any time.

**_@Throws_** [ThreadException](aro-core-ThreadException): the current
thread does not have a lock on the object

### **virtual [RString](aro-core-String) getType() final**

Returns a string containing the object’s runtime class name.

### **virtual bool equals([RObject](aro-core-Object) obj)**

Determines if this object's value is "equal to" the value of another.
In general, the _`equals`_ function:

- is reflexive: _`x->equals(x)`_ should return _`true`_;
- is symmetric: _`x->equals(y)`_ should return _`true`_ if and only
 if _`y->equals(x)`_ also returns _`true`_;
- is transitive: if _`x->equals(y)`_ returns true and _`y->equals(z)`_
 returns true then _`x->equals(z)`_ should return _`true`_;
- is consistent: multiple invocations of _`x->equals(y)`_ should
 consistently return _`true`_ or consistently return _`false`_,
 provided no information used in the _`equals`_ comparison is changed.
- for any non-null reference value _`x`_, _`x->equals(nullref)`_
 should return _`false`_.

The `Object` class’ implementation of the _`equals`_ function returns
_`true`_ if and only if _`x`_ and _`y`_ refer to the same object
(i.e. _`x == y`_ evaluates to _`true`_).

## Protected member functions

### **virtual void finalize()**

The _`finalize`_ function is called by the _ARM Facility_ on an object
when it determines that there are no more active references to the
object within the program. Derived classes may override and implement
a _`finalize`_ member function to release system resources held or to
perform other clean-up operations.

The _`finalize`_ function may take any action, including making this
object available again to other threads. The usual purpose of
_`finalize`_, however, is to perform clean-up actions before the
object is irrevocably deleted. The _`finalize`_ function is never
invoked more than once for any given object.

Any exception thrown by the _`finalize`_ function causes the
finalization of this object to be halted but is otherwise ignored.
