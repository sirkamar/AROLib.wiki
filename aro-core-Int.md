# class Int

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Int_

**Implements Interfaces:**  
aro::Comparable&lt;aro::Int&gt;, aro::io::Streamable&lt;aro::Int&gt;

using RInt = Ref&lt;Int&gt;

## <!-- horizontal separator -->

class **`Int`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-core-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-core-Comparable)`<`[`Int`](aro-core-Int)`>`**, **[`Streamable`](aro-io-Streamable)`<`[`Int`](aro-core-Int)`>`**

The class `Int` is an immutable object wrapper class for the primitive
`vint` type. The class enables the programmer to use integer data where
an object data type is required by wrapping the `vint` value in an `Int`
object.

## Public Data Members

### **static const vint MAX_VALUE**

the largest value that an integer can be set (i.e. 2<sup>31</sup>-1)

### **static const vint MIN_VALUE**

the smallest value that an integer can be set (i.e. -2<sup>31</sup>)

## Public Constructors

### **Int(vint val)**

constructs a newly allocated instance of an `Int` object with the
given `vint` value

### **Int([RString](aro-core-String) val)**

constructs a newly allocated instance of an `Int` object with the
integer value represented by the string argument.

## Public Member Functions

### **virtual vint hashCode()**

returns the hash code for this `Int`

**_@Overrides_** [hashCode](aro-core-Object#virtual-vint-hashcode) in class [Object](aro-core-Object)

### **virtual [RString](aro-core-String) toString()**

returns the string representation of the stored numeric value.

**_@Overrides_** [toString](aro-core-Object#virtual-rstring-tostring) in class [Object](aro-core-Object)

### **virtual vint intValue()**

returns the represented numeric value as an integer.

**_@Overrides_** [intValue](aro-core-Number#virtual-vint-intvalue--0) in class [Number](aro-core-Number)

### **virtual vlong longValue()**

returns the represented numeric value as a long integer.

**_@Overrides_** [longValue](aro-core-Number#virtual-vlong-longvalue--0) in class [Number](aro-core-Number)

### **virtual vfloat floatValue()**

returns the represented numeric value as a float.

**_@Overrides_** [floatValue](aro-core-Number#virtual-vfloat-floatvalue--0) in class [Number](aro-core-Number)

### **virtual vdouble doubleValue()**

returns the represented numeric value as a double. This may
involve rounding.

**_@Overrides_** [doubleValue](aro-core-Number#virtual-vdouble-doublevalue--0) in class [Number](aro-core-Number)

### **virtual vint compareTo(RInt num)**

compares the numeric value of this `Int` object with the numeric
value of the given `Int` object for order. The function returns
 `-1`, `0`, or `1` if the value of this `Int` object is less than,
 equal to, or greater than, respectively, the given `Int` object.

**_@Overrides_** [compareTo](aro-core-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-core-Comparable)&lt;[Int](aro-core-Int)&gt;

### **virtual vbool equals([RObject](aro-core-Object) obj)**

returns `true` if and only if _`type_of<Int>(obj)`_ returns `true` and the values of both are equal

**_@Overrides_** [equals](aro-core-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-core-Object)

### **static [RInt](aro-core-Int) valueOf(vint val)**

returns an `Int` object containing the given integer value

### **static vint parse([RString](aro-core-String) str)**

returns the `vint` value represented by the provided string.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): string parameter is incorrectly formatted.

### **static [RInt](aro-core-Int) valueOf([RString](aro-core-String) str)**

returns an `Int` object containing the integer value represented by the provided string.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): string parameter is incorrectly formatted.

## Protected member functions

### **virtual void readObject(io::[RObject](aro-core-Object)InputStream in)**

reads the `Int` object’s properties from the specified ObjectInputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while reading from stream.  
**_@Overrides_** [readObject](aro-io-Streamable#virtual-void-readobjectrobjectinputstream-in--0) in interface [Streamable](aro-io-Streamable)&lt;[Int](aro-core-Int)&gt;

### **virtual void writeObject(io::[RObject](aro-core-Object)OutputStream out)**

writes the `Int` object’s properties to the specified ObjectOutputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while writing to the stream.  
**_@Overrides_** [writeObject](aro-io-Streamable#virtual-void-writeobjectrobjectoutputstream-out--0) in interface [Streamable](aro-io-Streamable)&lt;[Int](aro-core-Int)&gt;
