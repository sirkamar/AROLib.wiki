# class Short

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Short_

**Implements Interfaces:**  
aro::Comparable&lt;aro::Short&gt;, aro::io::Streamable&lt;aro::Short&gt;

using RShort = Ref&lt;Short&gt;

## <!-- horizontal separator -->

class **`Short`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-Comparable)`<`[`Short`](aro-Short)`>`**, **`Streamable <`[`Short`](aro-Short)`>`**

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

### **Short([RString](aro-String) str)**

constructs a newly allocated instance of a `Short` object with the
`vshort` value represented by the string argument.

## Public Member Functions

### **virtual vint hashCode()**

returns the hash code for this `Short` object

**_@Overrides_** [hashCode](aro-Object#virtual-vint-hashcode) in class [Object](aro-Object)

### **virtual [RString](aro-String) toString()**

returns the string representation of the stored value.

**_@Overrides_** [toString](aro-Object#virtual-rstring-tostring) in class [Object](aro-Object)

### **virtual vint intValue()**

returns the represented numeric value as a `vint`.

**_@Overrides_** [intValue](aro-Number#virtual-vint-intvalue--0) in class [Number](aro-Number)

### **virtual vshort shortValue()**

returns the represented numeric value as a `vshort`.

**_@Overrides_** [shortValue](aro-Number#virtual-vshort-shortvalue) in class [Number](aro-Number)

### **virtual vlong longValue()**

returns the represented numeric value as a `vlong`.

**_@Overrides_** [longValue](aro-Number#virtual-vlong-longvalue--0) in class [Number](aro-Number)

### **virtual vfloat floatValue()**

returns the represented numeric value as a `vfloat`.

**_@Overrides_** [floatValue](aro-Number#virtual-vfloat-floatvalue--0) in class [Number](aro-Number)

### **virtual vdouble doubleValue()**

returns the represented numeric value as a `vdouble`.

**_@Overrides_** [doubleValue](aro-Number#virtual-vdouble-doublevalue--0) in class [Number](aro-Number)

### **virtual vbool equals([RObject](aro-Object) obj)**

returns `true` if and only if _`type_of<Short>(obj)`_ returns `true`
and the numeric values of both are equal

**_@Overrides_** [equals](aro-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-Object)

### **virtual vint compareTo([RShort](aro-Short) num)**

compares this `Short` object with the given `Short` object for order.
The function returns `-1`, `0`, or `1` if this object is less than,
equal to, or greater than, respectively, the value of given `Short`
object.

**_@Overrides_** [compareTo](aro-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-Comparable)&lt;[Short](aro-Short)&gt;

### **static [RShort](aro-Short) valueOf([RString](aro-String) str)**

returns a `Short` object containing the `vshort` value represented by
the given string.

**_@Throws_** [ArgumentException](aro-ArgumentException): string parameter is incorrectly formatted.

### **static [RShort](aro-Short) valueOf(vshort val)**

returns a `Short` object containing the given `vshort` value

### **static vshort parse([RString](aro-String) str)**

returns the `vshort` value represented by the given string.

**_@Throws_** [ArgumentException](aro-ArgumentException): string parameter is incorrectly formatted.

## Protected member functions

### **virtual void readObject(io::[RObject](aro-Object)InputStream s)**

reads the `Short` object’s properties from the specified ObjectInputStream.

**_@Throws_** IOException: error occurred while reading from stream.  
**_@Overrides_** readObject in interface io::Streamable&lt;[Short](aro-Short)&gt;

### **virtual void writeObject(io::[RObject](aro-Object)OutputStream s)**

writes the `Short` object’s properties to the specified ObjectOutputStream.

**_@Throws_** IOException: error occurred while writing to the stream.  
**_@Overrides_** writeObject in interface io::Streamable&lt;[Short](aro-Short)&gt;
