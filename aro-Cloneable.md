# interface Cloneable&lt;T&gt;

_aro::Interface_ **&lt;-** _aro::Cloneable&lt;T&gt;_

**Parameter Types:** T - the type of objects with which this object may be compared

A class that implements the Cloneable interface indicates to the _Object::clone()_ member function that it is ok for it to make a data member for data member copy of instances of that class.

Classes that implement this interface may override the _Object::clone()_ function if additional manipulation of the cloned object is required prior to it being returned.
