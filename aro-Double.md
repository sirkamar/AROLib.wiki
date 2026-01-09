# **class Double final**

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Double_

**Implements Interfaces:** aro::Cloneable&lt;aro::Double&gt;, aro::Comparable&lt;aro::Double&gt;, aro::io::Streamable&lt;aro::Double&gt;

The class Double is an object wrapper class for the primitive vdouble type. The class enables the programmer to use vdouble data where an object data type is required by wrapping the vdouble value in a Double object.

## Public member functions

### `Double()`

creates a Double object with the value zero (0.0)

### `Double(vdouble val)`

creates a Double object with the given value

### `Double(RDouble val)`

creates a Double object with the same value as val.

### `virtual vint hashCode()`

returns the hash code for this Double

_@overrides_ class Object

### `virtual RString toString()`

returns the String representation of the stored numeric value.

_@overrides_ class Object

### `virtual vint intValue()`

returns the represented numeric value as an integer. This may involve rounding or truncation.

_@overrides_ class Number

### `virtual vlong longValue()`

returns the represented numeric value as a long integer. This may involve rounding or truncation.

_@overrides_ class Number

### `virtual vfloat floatValue()`

returns the represented numeric value as a float. This may involve rounding.

_@overrides_ class Number

### `virtual vdouble doubleValue()`

returns the represented numeric value as a double. This may involve rounding.

_@overrides_ class Number

### `virtual vbool equals(RObject obj)`

returns true if and only if type_of&lt;Double&gt;(obj) returns true and the double values of both are equal.

_@overrides_ class Object

### `virtual vint compareTo(RDouble num)`

compares this Double object with the specified Double object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than the specified Double object.

_@overrides_ interface Comparable&lt;Double&gt;

### `static RDouble valueOf(vdouble val)`

returns a Double object containing the given double value

### `static vdouble parse(RString str)`

returns the double value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

### `static RDouble valueOf(RString str)`

returns a Double object containing the value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

## Protected member functions

### `virtual void readObject(io::RObjectInputStream s)`

reads the Double object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Double&gt;

### `virtual void writeObject(io::RObjectOutputStream s)`

writes the Double object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Double&gt;
