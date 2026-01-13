# class Double

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Double_

**Implements Interfaces:**  
aro::Comparable&lt;aro::Double&gt;, aro::io::Streamable&lt;aro::Double&gt;

using RDouble = Ref&lt;Double&gt;

## <!-- horizontal separator -->

class **`Double`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-Comparable)`<`[`Double`](aro-Double)`>`**, **`Streamable <`[`Double`](aro-Double)`>`**

The class `Double` is an immutable object wrapper class for the primitive
`vdouble` type. The class enables the programmer to use `vdouble` data
where an object data type is required by wrapping the vdouble value in
a `Double` object.

## Public Constructors

### **Double(vdouble val)**

constructs a newly allocated instance of a `Double` object with the
given value

## Public Member Functions

### **virtual vint hashCode()**

returns the hash code for this `Double`

**_@Overrides_** [hashCode](aro-Object#virtual-vint-hashcode) in class [Object](aro-Object)

### **virtual [RString](aro-String) toString()**

returns the `String` representation of the stored numeric value.

**_@Overrides_** [toString](aro-Object#virtual-rstring-tostring) in class [Object](aro-Object)

### **virtual vint intValue()**

returns the represented numeric value as an integer. This may involve rounding or truncation.

**_@Overrides_** [intValue](aro-Number#virtual-vint-intvalue--0) in class [Number](aro-Number)

### **virtual vlong longValue()**

returns the represented numeric value as a long integer. This may involve rounding or truncation.

**_@Overrides_** [longValue](aro-Number#virtual-vlong-longvalue--0) in class [Number](aro-Number)

### **virtual vfloat floatValue()**

returns the represented numeric value as a float. This may involve rounding.

**_@Overrides_** [floatValue](aro-Number#virtual-vfloat-floatvalue--0) in class [Number](aro-Number)

### **virtual vdouble doubleValue()**

returns the represented numeric value as a double. This may involve rounding.

**_@Overrides_** [doubleValue](aro-Number#virtual-vdouble-doublevalue--0) in class [Number](aro-Number)

### **virtual vbool equals([RObject](aro-Object) obj)**

returns `true` if and only if _`type_of<Double>(obj)`_ returns `true` and the values of both are equal.

**_@Overrides_** [equals](aro-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-Object)

### **virtual vint compareTo([RDouble](aro-Double) num)**

compares this `Double` object with the specified `Double`object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater, respectively, than the specified `Double` object.

**_@Overrides_** [compareTo](aro-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-Comparable)&lt;[Double](aro-Double)&gt;

### **static [RDouble](aro-Double) valueOf(vdouble val)**

returns a Double object containing the given double value

### **static vdouble parse([RString](aro-String) str)**

returns the primitive `vdouble` value represented by the given string.

**_@Throws_** [ArgumentException](aro-ArgumentException): string parameter is incorrectly formatted.

### **static [RDouble](aro-Double) valueOf([RString](aro-String) str)**

returns a `Double` object containing the value represented by the given string.

**_@Throws_** [ArgumentException](aro-ArgumentException): string parameter is incorrectly formatted.

## Protected Member Functions

### **virtual void readObject(io::RObjectInputStream s)**

reads the `Double` object’s properties from the specified ObjectInputStream.

**_@Throws_** IOException: error occurred while reading from stream.  
**_@Overrides_** readObject in interface io::Streamable&lt;[Double](aro-Double)&gt;

### **virtual void writeObject(io::RObjectOutputStream s)**

writes the `Double` object’s properties to the specified ObjectOutputStream.

**_@Throws_** IOException: error occurred while writing to the stream.  
**_@Overrides_** writeObject in interface io::Streamable&lt;[Double](aro-Double)&gt;
