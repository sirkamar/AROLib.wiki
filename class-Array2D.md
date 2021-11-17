**class Array2D&lt;T&gt;**<br/>
_aro::Object_ &lt;- _aro::Array&lt;aro::Array&lt;T&gt;&gt;_<br/>
Implements interfaces: _aro::Cloneable&lt;aro::Array2D&lt;T&gt;&gt;_, _aro::io::Streamable&lt;aro::Array2D&lt;T&gt;&gt;_<br/>
Parameter Types: T - the data type of the array elements

The template class Array2D is an typedef shortcut for Array&lt;Array&lt;T&gt;&gt; which encapsulates the standard 2-dimensional array type, i.e. array-of-arrays, into an object type with error checking ability. The Array2D data elements can be of any built-in primitive type or object class reference type. When creating an Array2D object the type parameter must be specified in angular brackets.

**Public member functions:**<br/>
`Array2D(int rows)`<br/>
creates a new Array2D with the specified size. The internal arrays are set to null and must be initialized separately.

_@throws_ ArgumentException: if specified array size is less than zero.

<br/>

`Array2D(RArray2D<T> arr)`<br/>
creates a new Array2D with the same size and data elements as the array arr

<br/>

`Array2D(int rows, int cols)`<br/>
creates a new Array2D with the specified size, i.e. rows, and initializes the internal arrays instances with the specified value, i.e. cols, as their size.

_@throws_ ArgumentException: if any of the specified array dimensions are negative.

<br/>

`virtual RObject clone()`<br/>
Creates and returns a copy of this Array2D object instance.

_@overrides_ class Object

<br/>

`virtual RArray2D<T> copyOf(int newSize)`<br/>
creates and returns a new array of specified size containing a copy of the data elements from the current array starting from element 0 up to the lesser of the specified size or current array length.

_@throws_ ArgumentException: specified size is less than zero.

<br/>

`virtual RArray2D<T> copyOf(int offset, int newSize)`<br/>
creates and returns a new array of specified size containing a copy of the data elements from the current array starting from the specified element offset up to the lesser of the specified size or current array length.

_@throws_ IndexException: array offset index is out of bounds.<br/>
_@throws_ ArgumentException: specified size is less than zero.

<br/>

`virtual void copy(int destPos, RArray2D<T> src, int srcPos, int num)`<br/>
copies num data elements from array src beginning at index srcPos into current array beginning at index destPos.

_@throws_ IndexException: array index is out of bounds.<br/>
_@throws_ ArgumentException: number of elements to copy exceeds available.

<br/>

**Protected member functions:**<br/>
`virtual void finalize() final`<br/>
executes the native array deallocation process.

<br/>

`virtual void writeObject(io::RObjectOutputStream s)`<br/>
writes the Array2D’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::StreamType&lt;Array2D&lt;T&gt;&gt;

<br/>

`virtual void readObject(io::RObjectInputStream s)`<br/>
reads the Array2D’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::StreamType&lt;Array2D&lt;T&gt;&gt;
