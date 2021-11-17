**class Array2D&lt;T&gt;**<br/>
_aro::Object_ &lt;- _aro::Array&lt;aro::Array&lt;T&gt;&gt;_ &lt;- _aro::Array2D&lt;T&gt;_<br/>
Implements interfaces: _aro::Cloneable&lt;aro::Array2D&lt;T&gt;&gt;_, _aro::io::Streamable&lt;aro::Array2D&lt;T&gt;&gt;_<br/>
Parameter Types: T - the data type of the array elements

The template class Array2D is an encapsulation of the standard 2-dimensional array type into an object type with error checking ability. In essence, the Array2D class is really an array-of-arrays. The Array2D data elements can be of any built-in primitive type or object reference type. When creating an Array2D object the type parameter must be specified in angular brackets.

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

**Protected member functions:**<br/>
`virtual void writeObject(io::RObjectOutputStream s)`<br/>
writes the Array2D’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.
_@overrides_ interface io::StreamType&lt;Array2D&lt;T&gt;&gt;

<br/>

`virtual void readObject(io::RObjectInputStream s)`<br/>
reads the Array2D’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.
_@overrides_ interface io::StreamType&lt;Array2D&lt;T&gt;&gt;
