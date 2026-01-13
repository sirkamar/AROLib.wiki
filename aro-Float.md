# class Float

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Float_

**Implements Interfaces:**  
aro::Comparable&lt;aro::Float&gt;, aro::io::Streamable&lt;aro::Float&gt;

using [RFloat](aro-Float) = Ref&lt;Float&gt;

## <!-- horizontal separator -->

class **`Float`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-Comparable)`<`[`Float`](aro-Float)`>`**, **`Streamable <`[`Float`](aro-Float)`>`**

The class `Float` is an immutable object wrapper class for the prinitive
`vfloat` type. The class enables the programmer to use the `vfloat`
data where an object data type is required by wrapping the `vfloat`
value in a `Float` object.

## Public Constructors

### **Float(vfloat val)**

constructs a newly allocated instance of a `Float` object with the
given value

## Public Member Functions

### **virtual vint hashCode()**

returns the hash code for this Float

**_@Overrides_** [hashCode](aro-Object#virtual-vint-hashcode) in class [Object](aro-Object)

### **virtual [RString](aro-String) toString()**

returns the String representation of the stored numeric value.

**_@Overrides_** [toString](aro-Object#virtual-rstring-tostring) in class [Object](aro-Object)

### **virtual vint intValue()**

returns the represented numeric value as an integer. This may
involve rounding or truncation.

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

returns `true` if and only if _`type_of<Float>(obj)`_ returns `true`
and the values of both are equal.

**_@Overrides_** [equals](aro-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-Object)

### **virtual vint compareTo([RFloat](aro-Float) num)**

compares this Float object with the specified Float object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than the specified Float object.

**_@Overrides_** [compareTo](aro-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-Comparable)&lt;[Float](aro-Float)&gt;

### **static [RFloat](aro-Float) valueOf(vfloat val)**

returns a Float object containing the given vfloat value

### **static vfloat parse([RString](aro-String) str)**

returns the vfloat value represented by the given string.

**_@Throws_** [ArgumentException](aro-ArgumentException): string parameter is incorrectly formatted.

### **static [RFloat](aro-Float) valueOf([RString](aro-String) str)**

returns a Float object containing the float value represented by the given string.

**_@Throws_** [ArgumentException](aro-ArgumentException): string parameter is incorrectly formatted.

## Protected member functions

### **virtual void readObject(io::[RObject](aro-Object)InputStream s)**

reads the `Float` object’s properties from the specified ObjectInputStream.

**_@Throws_** IOException: error occurred while reading from stream.  
**_@Overrides_** readObject in interface io::Streamable&lt;[Float](aro-Float)&gt;

### **virtual void writeObject(io::[RObject](aro-Object)OutputStream s)**

writes the `Float` object’s properties to the specified ObjectOutputStream.

**_@Throws_** IOException: error occurred while writing to the stream.  
**_@Overrides_** writeObject in interface io::Streamable&lt;[Float](aro-Float)&gt;
