**interface Comparable&lt;T&gt;**<br/>
_aro::Interface_ **&lt;-** _aro::Comparable&lt;T&gt;_<br/>
Parameter Types: T - the type of objects with which this object may be compared

The template interface Comparable provides a method for implementing classes to be able to provide comparisons between objects of their type.

**Public member functions:**<br/>
`virtual int compareTo(Ref<T> obj) = 0;`<br/>
Compares this object with the specified object for order. The contract for this function is that it returns a negative integer, zero, or a positive integer if this object is less than, equal to, or greater than the specified object, respectively. The implementation of this function should be consistent with the _equals_ function.
