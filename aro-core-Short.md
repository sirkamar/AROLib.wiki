# class Short

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Short_

**Implements Interfaces:**  
aro::Comparable&lt;aro::Short&gt;, aro::io::Streamable&lt;aro::Short&gt;

using RShort = Ref&lt;Short&gt;

## <!-- horizontal separator -->

class **`Short`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-core-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-core-Comparable)`<`[`Short`](aro-core-Short)`>`**, **[`Streamable`](aro-io-Streamable)`<`[`Short`](aro-core-Short)`>`**

The class `Short` is an immutable object wrapper class for the
primitive `vshort` type. The class enables the programmer to use
`vshort` data where an object data type is required by wrapping the
`vshort` value in a `Short` object.

## Public Data Members

### **static const vshort MAX_VALUE`

the largest value that a `vshort` can be set (i.e. 2<sup>15</sup>-1)

### **static const vshort MIN_VALUE`

the smallest value that a `vshort` can be set (i.e. -2<sup>15</sup>)

## Public Constructors

### **Short(vshort val)**

constructs a newly allocated instance of a `Short` object with the
given `vshort` value

### **Short([RString](aro-core-String) str)**

constructs a newly allocated instance of a `Short` object with the
`vshort` value represented by the string argument.

## Public Member Functions

### **virtual vint hashCode()**

returns the hash code for this `Short` object

**_@Overrides_** [hashCode](aro-core-Object#virtual-vint-hashcode) in class [Object](aro-core-Object)

### **virtual [RString](aro-core-String) toString()**

returns the string representation of the stored value.

**_@Overrides_** [toString](aro-core-Object#virtual-rstring-tostring) in class [Object](aro-core-Object)

### **virtual vint intValue()**

returns the represented numeric value as a `vint`.

**_@Overrides_** [intValue](aro-core-Number#virtual-vint-intvalue--0) in class [Number](aro-core-Number)

### **virtual vshort shortValue()**

returns the represented numeric value as a `vshort`.

**_@Overrides_** [shortValue](aro-core-Number#virtual-vshort-shortvalue) in class [Number](aro-core-Number)

### **virtual vlong longValue()**

returns the represented numeric value as a `vlong`.

**_@Overrides_** [longValue](aro-core-Number#virtual-vlong-longvalue--0) in class [Number](aro-core-Number)

### **virtual vfloat floatValue()**

returns the represented numeric value as a `vfloat`.

**_@Overrides_** [floatValue](aro-core-Number#virtual-vfloat-floatvalue--0) in class [Number](aro-core-Number)

### **virtual vdouble doubleValue()**

returns the represented numeric value as a `vdouble`.

**_@Overrides_** [doubleValue](aro-core-Number#virtual-vdouble-doublevalue--0) in class [Number](aro-core-Number)

### **virtual vbool equals([RObject](aro-core-Object) obj)**

returns `true` if and only if _`type_of<Short>(obj)`_ returns `true`
and the numeric values of both are equal

**_@Overrides_** [equals](aro-core-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-core-Object)

### **virtual vint compareTo([RShort](aro-core-Short) num)**

compares this `Short` object with the given `Short` object for order.
The function returns `-1`, `0`, or `1` if this object is less than,
equal to, or greater than, respectively, the value of given `Short`
object.

**_@Overrides_** [compareTo](aro-core-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-core-Comparable)&lt;[Short](aro-core-Short)&gt;

### **static [RShort](aro-core-Short) valueOf([RString](aro-core-String) str)**

returns a `Short` object containing the `vshort` value represented by
the given string.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): string parameter is incorrectly formatted.

### **static [RShort](aro-core-Short) valueOf(vshort val)**

returns a `Short` object containing the given `vshort` value

### **static vshort parse([RString](aro-core-String) str)**

returns the `vshort` value represented by the given string.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): string parameter is incorrectly formatted.

## Protected member functions

### **virtual void readObject(io::[RObject](aro-core-Object)InputStream in)**

reads the `Short` object’s properties from the specified ObjectInputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while reading from stream.  
**_@Overrides_** [readObject](aro-io-Streamable#virtual-void-readobjectrobjectinputstream-in--0) in interface [Streamable](aro-io-Streamable)&lt;[Short](aro-core-Short)&gt;

### **virtual void writeObject(io::[RObject](aro-core-Object)OutputStream out)**

writes the `Short` object’s properties to the specified ObjectOutputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while writing to the stream.  
**_@Overrides_** [writeObject](aro-io-Streamable#virtual-void-writeobjectrobjectoutputstream-out--0) in interface [Streamable](aro-io-Streamable)&lt;[Short](aro-core-Short)&gt;
