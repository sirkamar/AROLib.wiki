# class Long final

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Long_

**Implemented Interfaces:** aro::Cloneable&lt;aro::Long&gt;, aro::Comparable&lt;aro::Long&gt;, aro::io::Streamable&lt;aro::Long&gt;

The class Long is an object wrapper class for the primitive vlong type. The class enables the programmer to use the long integer data where an object data type is required by wrapping the vlong value in a Long object.

## Public data members

### `static const vlong MAX_VALUE`

the largest value that a long integer can be set (i.e. 2<sup>63</sup>-1)

### `static const vlong MIN_VALUE`

the smallest value that a long integer can be set (i.e. -2<sup>63</sup>)

## Public member functions

### `Long(vlong val)`

creates a Long object with the given value

### `Long(RString val)`

creates a Long object with the value represented by the string argument.

### `virtual vint hashCode()`

returns the hash code for this Long

_@overrides_ class Object

### `virtual RString toString()`

returns the string representation of the stored numeric value.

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

returns true if and only if type_of&lt;Long&gt;(obj) returns true and the long integer values of both are equal.

_@overrides_ class Object

### `virtual vint compareTo(RLong num)`

compares this Long object with the specified Long object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than the specified Long object.

_@overrides_ interface Comparable&lt;Long&gt;

### `static RLong valueOf(vlong val)`

returns a Long object containing the given long integer value

### `static vlong parse(RString str)`

returns the long integer value represented by the String str.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

### `static RLong valueOf(RString str)`

returns a Long object containing the long value represented by the given String.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

## Protected member functions

### `virtual void readObject(io::RObjectInputStream s)`

reads the Long object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Long&gt;

### `virtual void writeObject(io::RObjectOutputStream s)`

writes the Long object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Long&gt;
