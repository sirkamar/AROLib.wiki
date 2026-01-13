# class Long

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Long_

**Implemented Longerfaces:**  
aro::Comparable&lt;aro::Long&gt;, aro::io::Streamable&lt;aro::Long&gt;

using RLong = Ref&lt;Long&gt;

## <!-- horizontal separator -->

class **`Long`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-Comparable)`<`[`Long`](aro-Long)`>`**, **`Streamable <`[`Long`](aro-Long)`>`**

The class `Long` is an immutable object wrapper class for the primitive
`vlong` type. The class enables the programmer to use the `vlong` data
where an object data type is required by wrapping the `vlong` value in
a `Long` object.

## Public Data Members

### **static const vlong MAX_VALUE**

the largest value that a `vlong` can be set (i.e. 2<sup>63</sup>-1)

### **static const vlong MIN_VALUE**

the smallest value that a `vlong` can be set (i.e. -2<sup>63</sup>)

## Public Constructors

### **Long(vlong val)**

constructs a newly allocated instance of a `Long` object with the
given value

### **Long([RString](aro-String) val)**

constructs a newly allocated instance of a `Long` object with the
value represented by the string argument.

## Public Member Functions

### **virtual vint hashCode()**

returns the hash code for this Long

**_@Overrides_** [hashCode](aro-Object#virtual-vint-hashcode) in class [Object](aro-Object)

### **virtual [RString](aro-String) toString()**

returns the string representation of the stored numeric value.

**_@Overrides_** [toString](aro-Object#virtual-rstring-tostring) in class [Object](aro-Object)

### **virtual vint intValue()**

returns the represented numeric value as an integer. This may involve
rounding or truncation.

**_@Overrides_** [intValue](aro-Number#virtual-vint-intvalue--0) in class [Number](aro-Number)

### **virtual vlong longValue()**

returns the represented numeric value as a long integer. This may
involve rounding or truncation.

**_@Overrides_** [longValue](aro-Number#virtual-vlong-longvalue--0) in class [Number](aro-Number)

### **virtual vfloat floatValue()**

returns the represented numeric value as a float. This may involve
rounding.

**_@Overrides_** [floatValue](aro-Number#virtual-vfloat-floatvalue--0) in class [Number](aro-Number)

### **virtual vdouble doubleValue()**

returns the represented numeric value as a double. This may involve
rounding.

**_@Overrides_** [doubleValue](aro-Number#virtual-vdouble-doublevalue--0) in class [Number](aro-Number)

### **virtual vbool equals([RObject](aro-Object) obj)**

returns `true` if and only if _`type_of<Long>(obj)`_ returns `true`
and the `vlong` values of both are equal.

**_@Overrides_** [equals](aro-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-Object)

### **virtual vint compareTo(RLong num)**

compares this `Long` object with the specified `Long` object for order.
The function returns `-1`, `0`, or `1` if this object is less than,
equal to, or greater than, respectively, the specified `Long` object.

**_@Overrides_** [compareTo](aro-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-Comparable)&lt;[Long](aro-Long)&gt;

### **static RLong valueOf(vlong val)**

returns a `Long` object containing the given `vlong` value

### **static vlong parse([RString](aro-String) str)**

returns the `vlong` value represented by the provided string.

**_@Throws_** [ArgumentException](aro-ArgumentException): string parameter is incorrectly formatted.

### **static RLong valueOf([RString](aro-String) str)**

returns a `Long` object containing the long value represented by the
provided string.

**_@Throws_** [ArgumentException](aro-ArgumentException): string parameter is incorrectly formatted.

## Protected member functions

### **virtual void readObject(io::[RObject](aro-Object)InputStream s)**

reads the `Long` object’s properties from the specified ObjectInputStream.

**_@Throws_** IOException: error occurred while reading from stream.  
**_@Overrides_** readObject in interface io::Streamable&lt;[Long](aro-Long)&gt;

### **virtual void writeObject(io::[RObject](aro-Object)OutputStream s)**

writes the `Long` object’s properties to the specified ObjectOutputStream.

**_@Throws_** IOException: error occurred while writing to the stream.  
**_@Overrides_** writeObject in interface io::Streamable&lt;[Long](aro-Long)&gt;
