# class Double

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Double_

**Implements Interfaces:**  
aro::Comparable&lt;aro::Double&gt;, aro::io::Streamable&lt;aro::Double&gt;

using RDouble = Ref&lt;Double&gt;

## <!-- horizontal separator -->

class **`Double`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-core-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-core-Comparable)`<`[`Double`](aro-core-Double)`>`**, **[`Streamable`](aro-io-Streamable)`<`[`Double`](aro-core-Double)`>`**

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

**_@Overrides_** [hashCode](aro-core-Object#virtual-vint-hashcode) in class [Object](aro-core-Object)

### **virtual [RString](aro-core-String) toString()**

returns the `String` representation of the stored numeric value.

**_@Overrides_** [toString](aro-core-Object#virtual-rstring-tostring) in class [Object](aro-core-Object)

### **virtual vint intValue()**

returns the represented numeric value as an integer. This may involve rounding or truncation.

**_@Overrides_** [intValue](aro-core-Number#virtual-vint-intvalue--0) in class [Number](aro-core-Number)

### **virtual vlong longValue()**

returns the represented numeric value as a long integer. This may involve rounding or truncation.

**_@Overrides_** [longValue](aro-core-Number#virtual-vlong-longvalue--0) in class [Number](aro-core-Number)

### **virtual vfloat floatValue()**

returns the represented numeric value as a float. This may involve rounding.

**_@Overrides_** [floatValue](aro-core-Number#virtual-vfloat-floatvalue--0) in class [Number](aro-core-Number)

### **virtual vdouble doubleValue()**

returns the represented numeric value as a double. This may involve rounding.

**_@Overrides_** [doubleValue](aro-core-Number#virtual-vdouble-doublevalue--0) in class [Number](aro-core-Number)

### **virtual vbool equals([RObject](aro-core-Object) obj)**

returns `true` if and only if _`type_of<Double>(obj)`_ returns `true` and the values of both are equal.

**_@Overrides_** [equals](aro-core-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-core-Object)

### **virtual vint compareTo([RDouble](aro-core-Double) num)**

compares this `Double` object with the specified `Double`object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater, respectively, than the specified `Double` object.

**_@Overrides_** [compareTo](aro-core-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-core-Comparable)&lt;[Double](aro-core-Double)&gt;

### **static [RDouble](aro-core-Double) valueOf(vdouble val)**

returns a Double object containing the given double value

### **static vdouble parse([RString](aro-core-String) str)**

returns the primitive `vdouble` value represented by the given string.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): string parameter is incorrectly formatted.

### **static [RDouble](aro-core-Double) valueOf([RString](aro-core-String) str)**

returns a `Double` object containing the value represented by the given string.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): string parameter is incorrectly formatted.

## Protected Member Functions

### **virtual void readObject([RObjectInputStream](aro-io-ObjectInputStream) in)**

reads the `Double` object’s properties from the specified ObjectInputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while reading from stream.  
**_@Overrides_** [readObject](aro-io-Streamable#virtual-void-readobjectrobjectinputstream-in--0) in interface [Streamable](aro-io-Streamable)&lt;[Double](aro-core-Double)&gt;

### **virtual void writeObject([RObjectOutputStream](aro-io-ObjectOutputStream) out)**

writes the `Double` object’s properties to the specified ObjectOutputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while writing to the stream.  
**_@Overrides_** [writeObject](aro-io-Streamable#virtual-void-writeobjectrobjectoutputstream-out--0) in interface [Streamable](aro-io-Streamable)&lt;[Double](aro-core-Double)&gt;
