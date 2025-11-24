# class Short final

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Short_

**Implements Interfaces:** aro::Cloneable&lt;aro::Short&gt;, aro::Comparable&lt;aro::Short&gt;, aro::io::Streamable&lt;aro::Short&gt;

The class Short is an object wrapper class for the primitive vshort type. The class enables the programmer to use short data where an object data type is required by wrapping the vshort value in a Short object.

## Public data members

### `static const vshort MAX_VALUE`

the largest value that a short can be set (i.e. 2<sup>15</sup>-1)

### `static const vshort MIN_VALUE`

the smallest value that a short can be set (i.e. -2<sup>15</sup>)

## Public member functions

### `Short(vshort val)`

creates a Short object with the given short value

### `Short(RString str)`

creates a Short object with the short value represented by the string argument.

### `virtual vint intValue()`

returns the represented numeric value as an integer.

_@overrides_ class Number

### `virtual vint hashCode()`

returns the hash code for this Short object

_@overrides_ class Object

### `virtual RString toString()`

returns the string representation of the stored value.

_@overrides_ class Object

### `virtual vshort shortValue()`

returns the represented numeric value as a short.

_@overrides_ class Number

### `virtual vlong longValue()`

returns the represented numeric value as a long.

_@overrides_ class Number

### `virtual vfloat floatValue()`

returns the represented numeric value as a float.

_@overrides_ class Number

### `virtual vdouble doubleValue()`

returns the represented numeric value as a double.

_@overrides_ class Number

### `virtual vbool equals(RObject obj)`

returns true if and only if type_of&lt;Short&gt;(obj) returns true and the numeric values of both are equal

_@overrides_ class Object

### `virtual vint compareTo(RShort num)`

compares this Short object with the given Short object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than, respectively, the value of given Short object.

_@overrides_ interface Comparable&lt;Short&gt;

### `static RShort valueOf(RString str)`

returns a Short object containing the short value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

### `static RShort valueOf(vshort val)`

returns a Short object containing the given short value

### `static vshort parse(RString str)`

returns the short value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

## Protected member functions

### `virtual void readObject(io::RObjectInputStream s)`

reads the Short object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Short&gt;

### `virtual void writeObject(io::RObjectOutputStream s)`

writes the Short object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Short&gt;
