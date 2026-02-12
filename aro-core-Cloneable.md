# interface Cloneable&lt;T&gt;

namespace [`aro`](aro)

_aro::Interface_ **&lt;-** _aro::Cloneable&lt;T&gt;_

**Parameter Types:**  
T - the type of objects with which this object may be compared

using RCloneable&lt;T&gt; = Ref&lt;Cloneable&lt;T&gt;&gt;

## <!-- horizontal separator -->

interface **`Cloneable<T>`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Interface`](aro-core-Interface)**  

A class that implements the `Cloneable` interface indicates to the
_`Object::clone()`_ member function that it is ok for it to make a
data member for data member copy of instances of that class.

Invoking the _`clone`_ member function inherited from class `Object`
on an instance of a class that does not implement the `Cloneable`
interface results in the exception
[UnsupportedException](aro-core-UnsupportedException) being thrown.

If additional manipulation of the cloned object is required prior
to it being returned, classes that implement this interface _should_
override the `clone` member function and invoke _`ParentClass::clone()`_
to acquire the cloned object.
