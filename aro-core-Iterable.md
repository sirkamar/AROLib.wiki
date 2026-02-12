# interface Iterable&lt;T&gt;

namespace [`aro`](aro)

_aro::Interface_ **&lt;-** _aro::Iterable&lt;T&gt;_

**Parameter Types:**  
T - the type of elements returned by the iterator

using RIterable&lt;T&gt; = Ref&lt;Iterable&lt;T&gt;&gt;

## <!-- horizontal separator -->

interface **`Iterable<T>`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Interface`](aro-core-Interface)**  

The interface `Iterable` represents a traversable collection. A class
that implements the `Iterable` interface must provide a member
function that returns an `Iterator` that allows for the sequential
traversal of the elements in the collection. Implementing this
interface allows an object to be the target of the “range-based for”
operator as well as the _`aro::for_each`_ operation.

## Public Member Functions

### **virtual util::RIterator&lt;T&gt;&gt; iterator() = 0**

returns an iterator over the collection of elements of type `T`.
