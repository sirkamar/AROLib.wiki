# class Float

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Float_

**Implements Interfaces:**  
aro::Comparable&lt;aro::Float&gt;, aro::io::Streamable&lt;aro::Float&gt;

using [RFloat](aro-core-Float) = Ref&lt;Float&gt;

## <!-- horizontal separator -->

class **`Float`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-core-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-core-Comparable)`<`[`Float`](aro-core-Float)`>`**, **[`Streamable`](aro-io-Streamable)`<`[`Float`](aro-core-Float)`>`**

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

**_@Overrides_** [hashCode](aro-core-Object#virtual-vint-hashcode) in class [Object](aro-core-Object)

### **virtual [RString](aro-core-String) toString()**

returns the String representation of the stored numeric value.

**_@Overrides_** [toString](aro-core-Object#virtual-rstring-tostring) in class [Object](aro-core-Object)

### **virtual vint intValue()**

returns the represented numeric value as an integer. This may
involve rounding or truncation.

**_@Overrides_** [intValue](aro-core-Number#virtual-vint-intvalue--0) in class [Number](aro-core-Number)

### **virtual vlong longValue()**

returns the represented numeric value as a long integer. This may
involve rounding or truncation.

**_@Overrides_** [longValue](aro-core-Number#virtual-vlong-longvalue--0) in class [Number](aro-core-Number)

### **virtual vfloat floatValue()**

returns the represented numeric value as a float. This may involve
rounding.

**_@Overrides_** [floatValue](aro-core-Number#virtual-vfloat-floatvalue--0) in class [Number](aro-core-Number)

### **virtual vdouble doubleValue()**

returns the represented numeric value as a double. This may involve
rounding.

**_@Overrides_** [doubleValue](aro-core-Number#virtual-vdouble-doublevalue--0) in class [Number](aro-core-Number)

### **virtual vbool equals([RObject](aro-core-Object) obj)**

returns `true` if and only if _`type_of<Float>(obj)`_ returns `true`
and the values of both are equal.

**_@Overrides_** [equals](aro-core-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-core-Object)

### **virtual vint compareTo([RFloat](aro-core-Float) num)**

compares this Float object with the specified Float object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than the specified Float object.

**_@Overrides_** [compareTo](aro-core-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-core-Comparable)&lt;[Float](aro-core-Float)&gt;

### **static [RFloat](aro-core-Float) valueOf(vfloat val)**

returns a Float object containing the given vfloat value

### **static vfloat parse([RString](aro-core-String) str)**

returns the vfloat value represented by the given string.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): string parameter is incorrectly formatted.

### **static [RFloat](aro-core-Float) valueOf([RString](aro-core-String) str)**

returns a Float object containing the float value represented by the given string.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): string parameter is incorrectly formatted.

## Protected member functions

### **virtual void readObject(io::[RObject](aro-core-Object)InputStream in)**

reads the `Float` object’s properties from the specified ObjectInputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while reading from stream.  
**_@Overrides_** [readObject](aro-io-Streamable#virtual-void-readobjectrobjectinputstream-in--0) in interface [Streamable](aro-io-Streamable)&lt;[Float](aro-core-Float)&gt;

### **virtual void writeObject(io::[RObject](aro-core-Object)OutputStream out)**

writes the `Float` object’s properties to the specified ObjectOutputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while writing to the stream.  
**_@Overrides_** [writeObject](aro-io-Streamable#virtual-void-writeobjectrobjectoutputstream-out--0) in interface [Streamable](aro-io-Streamable)&lt;[Float](aro-core-Float)&gt;
