# class Float final

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Float_

**Implements Interfaces:** aro::Cloneable&lt;aro::Float&gt;, aro::Comparable&lt;aro::Float&gt;, aro::io::Streamable&lt;aro::Float&gt;

The class Float is an object wrapper class for the prinitive vfloat type. The class enables the programmer to use the vfloat data where an object data type is required by wrapping the vfloat value in a Float object.

## Public member functions

### `Float()`

creates a Float object with the value zero (0.0)

### `Float(vfloat val)`

creates a Float object with the given value

### `Float(RFloat val)`

creates a Float object with the same value as val

### `virtual vint hashCode()`

returns the hash code for this Float

_@overrides_ class Object

### `virtual String toString()`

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

returns true if and only if type_of&lt;Float&gt;(obj) returns true and the float values of both are equal.

_@overrides_ class Object

### `virtual vint compareTo(RFloat num)`

compares this Float object with the specified Float object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than the specified Float object.

_@overrides_ interface Comparable&lt;Float&gt;

### `static RFloat valueOf(vfloat val)`

returns a Float object containing the given vfloat value

### `static vfloat parse(RString str)`

returns the vfloat value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

### `static RFloat valueOf(RString str)`

returns a Float object containing the float value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

## Protected member functions

### `virtual void readObject(io::RObjectInputStream s)`

reads the Float object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Float&gt;

### `virtual void writeObject(io::RObjectOutputStream s)`

writes the Float object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Float&gt;
