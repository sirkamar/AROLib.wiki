# class Array2D&lt;T&gt;

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Array2D&lt;T&gt;_

**Implements interfaces:**  
_aro::Cloneable&lt;aro::Array2D&lt;T&gt;&gt;_, _aro::io::Streamable&lt;aro::Array2D&lt;T&gt;&gt;_

**Parameter Types:**  
T - the type of the elements in the array

using RArray2D&lt;T&gt; = Ref&lt;Array2D&lt;T&gt;&gt;

## <!-- horizontal separator -->

class **`Array2D<T>`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-Object)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Cloneable`](aro-Cloneable)`<`[`Array2D`](aro-Array2D)`<T> >`**, **`io::Streamable <`[`Array2D`](aro-Array2D)`<T> >`**

The template `Array2D<T>` type is an alias for an `Array<Array<T>>` template specialization
which encapsulates the standard 2-dimensional array type, i.e. array-of-arrays, into an object type with
error checking ability. The `Array2D` elements can be of any primitive or reference type.

## Public Data Members

### **const vint length**

the length of the `Array2D`. The length cannot be altered once created.

## Public Constructors

### **Array2D(vint rows)**

constructs a newly allocated `Array2D` instance with the specified size. The internal arrays are set to null and must be initialized separately.

**_@Throws_** [ArgumentException](aro-ArgumentException): if specified array size is less than zero.

### **Array2D([RArray2D](aro-Array2D)&lt;T&gt; arr)**

constructs a newly allocated `Array2D` instance with the same size and data elements as the array arr

### **Array2D(vint rows, vint cols)**

constructs a newly allocated `Array2D` instance of size specified by `rows`, and creates the internal array instances of size specified by `cols`.

**_@Throws_** [ArgumentException](aro-ArgumentException): if any of the specified array dimensions are negative.

## Public Member Functions

### **virtual [RObject](aro-Object) clone()**

Creates and returns a copy of this `Array2D` object instance.

**_@Overrides_** [clone](aro-Object#virtual-robject-clone) in class [Object](aro-Object)

### **virtual [RString](aro-String) toString()**

Returns a string representation of the `Array2D` instance and its elements.

**_@Overrides_** [toString](aro-Object#virtual-rstring-tostring) in class [Object](aro-Object)

### **virtual [RArray](aro-Array)&lt;T&gt; get(vint index) final**

Retrieves the sub-array at specified index. This is equivalent to
using the subcript operator on an `Array2D` reference variable, e.g.

```cpp
RArray2D<vint> arr = {{1, 2}, {3, 4}};
RArray<vint> arr1 = arr->get(1);
RArray<vint> arr2 = arr[1];
System::out->println("Values are " + String::valueOf(arr1)
    + " and " + String::valueOf(arr2));

vint num1 = arr->get(0)->get(1); // value 2
vint num2 = arr[1][0]; // value 3
System::out->println("Values are " + String::valueOf(num1)
    + " and " + String::valueOf(num2));
```

### **virtual void set(vint index, [RArray](aro-Array)&lt;T&gt; item) final**

Updates, i.e. replaces, the sub-array at the specified index. This
is equivalent to using subscript operator on an `Array2D` reference
variable, e.g.

```cpp
RArray2D<vint> arr = {{1, 2}, {3, 4}};
arr->set(0, {5, 6});
arr[1] = {7, 8};
System::out.println(arr);

arr->get(0)->set(1, 0);
arr[1][0] = 9;
System::out.println(arr);
```

### **virtual [RArray2D](aro-Array2D)&lt;T&gt; copyOf(vint newSize)**

creates and returns a new `Array2D` of specified size containing a copy of the data elements from the current array starting from element 0 up to the lesser of the specified size or current array length.

**_@Throws_** [ArgumentException](aro-ArgumentException): specified size is less than zero.

### **virtual [RArray2D](aro-Array2D)&lt;T&gt; copyOf(vint offset, vint newSize)**

creates and returns a new `Array2D` of specified size containing a copy of the data elements from the current array starting from the specified element offset up to the lesser of the specified size or current array length.

**_@Throws_** [IndexException](aro-IndexException): array offset index is out of bounds.  
**_@Throws_** [ArgumentException](aro-ArgumentException): specified size is less than zero.

### **virtual void copy(vint destPos, [RArray2D](aro-Array2D)&lt;T&gt; src, vint srcPos, vint num)**

copies num data elements from array src beginning at index srcPos into current array beginning at index destPos.

**_@Throws_** [IndexException](aro-IndexException): array index is out of bounds.  
**_@Throws_** [ArgumentException](aro-ArgumentException): number of elements to copy exceeds available.

## Protected member functions

### **virtual void readObject(io::RObjectInputStream s)**

reads the properties of the `Array2D` from the specified ObjectInputStream.

**_@Throws_** IOException: error occurred while reading from stream.  
**_@Overrides_** readObject in interface Streamable&lt;[Array2D](aro-Array2D)&lt;T&gt;&gt;

### **virtual void writeObject(io::RObjectOutputStream s)**

writes the properties of the `Array2D` to the specified ObjectOutputStream.

**_@Throws_** IOException: error occurred while writing to the stream.  
**_@Overrides_** writeObject in interface Streamable&lt;[Array2D](aro-Array2D)&lt;T&gt;&gt;
