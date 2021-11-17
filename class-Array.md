**class Array&lt;T&gt;**<br/>
_aro::Object_ &lt;- _aro::Array&lt;T&gt;_<br/>
Implements interfaces: aro::Cloneable&lt;aro::Array&lt;T&gt;&gt;, aro::io::Streamable&lt;aro::Array&lt;T&gt;&gt;<br/>
Parameter Types: T - the data type of the array elements

The template class Array is an encapsulation of the standard array type into an object type with error checking ability. The Array data elements can be of any built-in primitive type or object class reference type. When creating an Array object, the type parameter must be specified in angular brackets.

**Public data members:**<br/>
`const int length`<br/>
the Array’s length. The length of the array cannot be altered once created.

<br/>

**Public member functions:**<br/>
`Array(int size)`<br/>
creates a new Array with the specified size.

_@throws_ ArgumentException: if specified array size is less than zero.

<br/>

`Array(RArray<T> arr)`<br/>
creates a new Array with the same size and elements as the specified array.

<br/>

`virtual RObject clone()`<br/>
Creates and returns a copy of this array object instance.

_@overrides_ class Object

<br/>

`virtual RArray<T> copyOf(int newSize)`<br/>
creates and returns a new array of specified size containing a copy of the data elements from the current array starting from element 0 up to the lesser of the specified size or current array length.

_@throws_ ArgumentException: specified size is less than zero.

<br/>

`virtual RArray<T> copyOf(int offset, int newSize)`<br/>
creates and returns a new array of specified size containing a copy of the data elements from the current array starting from the specified element offset up to the lesser of the specified size or current array length.

_@throws_ IndexException: array offset index is out of bounds.<br/>
_@throws_ ArgumentException: specified size is less than zero.

<br/>

`virtual void copy(int destPos, RArray<T> src, int srcPos, int num)`<br/>
copies num data elements from array src beginning at index srcPos into current array beginning at index destPos.

_@throws_ IndexException: array index is out of bounds.<br/>
_@throws_ ArgumentException: number of elements to copy exceeds available.

<br/>

**Protected member functions:**<br/>
`virtual void finalize() final`<br/>
executes the native array deallocation process.

<br/>

`virtual void writeObject(io::RObjectOutputStream s)`<br/>
writes the array’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Array&lt;T&gt;&gt;

<br/>

`virtual void readObject(io::RObjectInputStream s)`<br/>
reads the array’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Array&lt;T&gt;&gt;
