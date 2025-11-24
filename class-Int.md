# class Int final

_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Int_

**Implements Interfaces:** aro::Cloneable&lt;aro::Int&gt;, aro::Comparable&lt;aro::Int&gt;, aro::io::Streamable&lt;aro::Int&gt;

The class Int is an object wrapper class for the primitive vint type. The class enables the programmer to use integer data where an object data type is required by wrapping the vint value in an Int object.

## Public data members

### `static const vint MAX_VALUE`

the largest value that an integer can be set (i.e. 2<sup>31</sup>-1)

### `static const vint MIN_VALUE`

the smallest value that an integer can be set (i.e. -2<sup>31</sup>)

## Public member functions

### `Int(vint val)`

creates an Int object with the given int value

### `Int(RString val)`

creates an Int object with the integer value represented by the string argument.

### `virtual vint hashCode()`

returns the hash code for this Int

_@overrides_ class Object

### `virtual RString toString()`

returns the String representation of the stored numeric value.

_@overrides_ class Object

### `virtual vint intValue()`

returns the represented numeric value as an integer.

_@overrides_ class Number

### `virtual vlong longValue()`

returns the represented numeric value as a long integer.

_@overrides_ class Number

### `virtual vfloat floatValue()`

returns the represented numeric value as a float.

_@overrides_ class Number

### `virtual vdouble doubleValue()`

returns the represented numeric value as a double. This may involve rounding.

_@overrides_ class Number

### `virtual vint compareTo(RInt num)`

compares the numeric value of this Int object with the numeric value of the given Int object for order. The function returns -1, 0, or 1 if the value of this Int object is less than, equal to, or greater than the given Int object.

_@overrides_ interface Comparable&lt;Int&gt;

### `virtual vbool equals(RObject obj)`

returns true if and only if type_of&lt;Int&gt;(obj) returns true and the integer values of both are equal

_@overrides_ class Object

### `static RInt valueOf(vint val)`

returns an Int object containing the given integer value

### `static vint parse(RString str)`

returns the integer value represented by the String str.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

### `static RInt valueOf(RString str)`

returns an Int object containing the integer value represented by the String str.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

## Protected member functions

### `virtual void readObject(io::RObjectInputStream s)`

reads the Int object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Int&gt;

### `virtual void writeObject(io::RObjectOutputStream s)`

writes the Int object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Int&gt;
