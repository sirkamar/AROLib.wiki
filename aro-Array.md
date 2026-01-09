# class Array&lt;T&gt;

_aro::Object_ **&lt;-** _aro::Array&lt;T&gt;_

**Implements interfaces:**</br>
aro::Cloneable&lt;aro::Array&lt;T&gt;&gt;, aro::io::Streamable&lt;aro::Array&lt;T&gt;&gt;

**Type Parameters:**</br>
T - the type elements in the array

namespace [`aro`](aro)

class **`Array<T>`** final</br>
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-Object)**</br>
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Cloneable<Array<T>>`](aro-Cloneable)**, **`io::Streamable<Array<T>>`**

The class `Array` is an encapsulation of the standard array type into an object type with error checking ability.
The `Array` elements can be of any primitive or reference type.

## Public Data Members

### const vint length

the Array’s length. The length of the array cannot be altered once created.

## Public Constructors

### Array(vint size)

constructs a newly allocated `Array` instance of the specified size.

**_@Throws_** [ArgumentException](aro-ArgumentException): if specified array size is less than zero.

### Array([RArray&lt;T&gt;](aro-Array) arr)

constructs a newly allocated `Array` instance with the same size and elements as the array parameter.

## Public Member Functions

### virtual [RObject](aro-Object) clone()

Creates and returns a copy of this array object instance.

**_@Overrides_** [Object::clone()](aro-Object#virtual-robject-clone)

### virtual [RArray&lt;T&gt;](aro-Array) copyOf(vint newSize)

creates and returns a new array of specified size containing a copy of the data elements from the
current array starting from element 0 up to the lesser of the specified size or current array length.

**_@Throws_** ArgumentException: specified size is less than zero.

### virtual [RArray&lt;T&gt;](aro-Array) copyOf(vint offset, vint newSize)

creates and returns a new array of specified size containing a copy of the data elements from the
current array starting from the specified element offset up to the lesser of the specified size or
current array length.

**_@Throws_** [IndexException](aro-IndexException): array offset index is out of bounds.</br>
**_@Throws_** [ArgumentException](aro-ArgumentException): specified size is less than zero.

### virtual void copy(vint destPos, [RArray&lt;T&gt;](aro-Array) src, vint srcPos, vint num)

copies num data elements from array src beginning at index srcPos into current array beginning at index destPos.

**_@Throws_** [IndexException](aro-IndexException): array index is out of bounds.</br>
**_@Throws_** [ArgumentException](aro-ArgumentException): number of elements to copy exceeds available.

## Protected Member Functions

### virtual void finalize() final

executes the native array deallocation process.

### virtual void writeObject(io::RObjectOutputStream s)

writes the array’s properties to the specified ObjectOutputStream.

**_@Throws_** IOException: error occurred while writing to the stream.</br>
**_@Overrides_** io::Streamable&lt;Array&lt;T&gt;&gt;

### virtual void readObject(io::RObjectInputStream s)

reads the array’s properties from the specified ObjectInputStream.

**_@Throws_** IOException: error occurred while reading from stream.</br>
**_@Overrides_** io::Streamable&lt;Array&lt;T&gt;&gt;
