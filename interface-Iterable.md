**interface Iterable&lt;T&gt;**<br/>
_aro::Interface_ **&lt;-** _aro::Iterable&lt;T&gt;_<br/>
Parameter Types: T - the type of elements returned by the iterator

The template interface Iterable represents a traversable collection. A class that implements Iterable must provide a member function that returns an Iterator that allows for the sequential traversal of the elements in the collection. Implementing this interface allows an object to be the target of the “range-based for” operator and the aro::for_each operation.

**Public member functions:**<br/>
`virtual util::RIterator<T> iterator() = 0`<br/>
returns an iterator over the collection of elements of type T.
