# interface Comparable&lt;T&gt;

namespace [`aro`](aro)

_aro::Interface_ **&lt;-** _aro::Comparable&lt;T&gt;_

**Parameter Types:**  
T - the type of objects with which this object may be compared

using RComparable&lt;T&gt; = Ref&lt;Comparable&lt;T&gt;&gt;

## <!-- horizontal separator -->

interface **`Comparable<T>`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Interface`](aro-core-Interface)**  

The template interface Comparable specifies a method for implementing
classes to be able to provide comparisons between objects of their type.

## Public member functions

### **virtual int compareTo([Ref](aro-core-CoreUtils#ref)&lt;T&gt; obj) = 0**

Compares this object with the specified object for order. The contract
for this function is that it returns a negative integer, zero, or a
positive integer if this object is less than, equal to, or greater
than the specified object, respectively. The implementation of this
function should be consistent with the _`equals`_ function.
