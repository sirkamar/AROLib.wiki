# class Array&lt;T&gt;

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Array&lt;T&gt;_

**Implements interfaces:**  
aro::Cloneable&lt;aro::Array&lt;T&gt;&gt;, aro::io::Streamable&lt;aro::Array&lt;T&gt;&gt;

**Type Parameters:**  
T - the type elements in the array

using RArray&lt;T&gt; = Ref&lt;Array&lt;T&gt;&gt;

## <!-- horizontal separator -->

class **`Array<T>`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-Object)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Cloneable`](aro-Cloneable)`<`[`Array`](aro-Array)`<T> >`**, **`Streamable <`[`Array`](aro-Array)`<T> >`**

The class `Array` is an encapsulation of the standard array type into an object type with error checking ability.
The `Array` elements can be of any primitive or reference type.

## Public Data Members

### **const vint length**

the `Array`’s length. The length of the array cannot be altered once created.

## Public Constructors

### **Array(vint size)**

constructs a newly allocated `Array` instance of the specified size.

**_@Throws_** [ArgumentException](aro-ArgumentException): if specified array size is less than zero.

### **Array([RArray](aro-Array)&lt;T&gt; arr)**

constructs a newly allocated `Array` instance with the same size and elements as the array parameter.

## Public Member Functions

### **virtual [RObject](aro-Object) clone()**

Creates and returns a copy of this array object instance.

**_@Overrides_** [clone](aro-Object#virtual-robject-clone) in class [Object](aro-Object)

### **virtual [RString](aro-String) toString()**

Returns a string representation of the `Array` instance and its elements.

**_@Overrides_** [toString](aro-Object#virtual-rstring-tostring) in class [Object](aro-Object)

### **virtual T get(vint index) final**

Retrieves the item from the array at specified index. This is equivalent
to using the subcript operator on an `Array` reference variable, e.g.

```cpp
RArray<vint> arr = {1, 2, 3};
vint num1 = arr->get(1);
vint num2 = arr[1];
System::out->println("Values are " + String::valueOf(num1)
    + " and " + String::valueOf(num2));
```

### **virtual void set(vint index, T item) final**

Updates, i.e. replaces, the item in the array at the specified index.
This is equivalent to using subscript operator on an `Array` reference
variable, e.g.

```cpp
RArray<vint> arr = {1, 2, 3};
arr->set(1, 0);
arr[2] = -1;
System::out.println(arr);
```

### **virtual [RArray](aro-Array)&lt;T&gt; copyOf(vint newSize)**

creates and returns a new array of specified size containing a copy of the data elements from the
current array starting from element 0 up to the lesser of the specified size or current array length.

**_@Throws_** [ArgumentException](aro-ArgumentException): specified size is less than zero.

### **virtual [RArray](aro-Array)&lt;T&gt; copyOf(vint offset, vint newSize)**

creates and returns a new array of specified size containing a copy of the data elements from the
current array starting from the specified element offset up to the lesser of the specified size or
current array length.

**_@Throws_** [IndexException](aro-IndexException): array offset index is out of bounds.  
**_@Throws_** [ArgumentException](aro-ArgumentException): specified size is less than zero.

### **virtual void copy(vint destPos, [RArray](aro-Array)&lt;T&gt; src, vint srcPos, vint num)**

copies num data elements from array src beginning at index srcPos into current array beginning at index destPos.

**_@Throws_** [IndexException](aro-IndexException): array index is out of bounds.  
**_@Throws_** [ArgumentException](aro-ArgumentException): number of elements to copy exceeds available.

## Protected Member Functions

### **virtual void writeObject(io::RObjectOutputStream s)**

writes the array’s properties to the specified ObjectOutputStream.

**_@Throws_** IOException: error occurred while writing to the stream.  
**_@Overrides_** readObject in interface io::Streamable&lt;[Array](aro-Array)&lt;T&gt;&gt;

### **virtual void readObject(io::RObjectInputStream s)**

reads the array’s properties from the specified ObjectInputStream.

**_@Throws_** IOException: error occurred while reading from stream.  
**_@Overrides_** writeObject in interface io::Streamable&lt;[Array](aro-Array)&lt;T&gt;&gt;
