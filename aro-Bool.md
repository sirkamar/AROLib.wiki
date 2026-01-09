# class Bool final

_aro::Object_ **&lt;-** _aro::Bool_

**Implements interfaces:** aro::Cloneable&lt;aro::Bool&gt;, aro::Comparable&lt;aro::Bool&gt;, aro::io::Streamable&lt;aro::Bool&gt;

The class Bool is an object wrapper class for the primitive vbool type. The class enables the programmer to use boolean data where an object data type is required by wrapping the boolean value in a Bool object.

## Public data members

### `static const RBool IS_TRUE`

a constant Bool object with the value true

### `static const RBool IS_FALSE`

a constant Bool object with the value false

## Public member functions

### `Bool(vbool val)`

creates a Bool object representing the given vbool value. Note it is generally a better choice to use the valueOf(vbool) function as it is likely to have a much better time and space performance.

### `Bool(RString str)`

creates a Bool object representing the value true if the string argument is not null and is equal, ignoring case, to the string "true", otherwise represents false.

### `virtual vint hashCode()`

returns the hash code for this Bool object, i.e. the integer 1231 if this object represents true, or the integer 1237 if this object represents false.

_@overrides_ class Object

### `virtual vbool boolValue()`

returns the value of the Bool object as a primitive vbool type value.

### `virtual RString toString()`

returns the string "true" if the Bool object’s value is true otherwise returns the string "false".

_@overrides_ class Object

### `virtual vbool equals(RObject obj)`

returns true if and only if _*type_of&lt;Bool&gt;(obj)*_ returns true and the boolean values of both objects are equal.

_@overrides_ class Object

### `virtual vint compareTo(RBool b)`

compares this Bool object with the specified Bool object. Returns zero if this object represents the same boolean value as the argument, 1 if this object represents true and the argument represents false, and -1 value if this object represents false and the argument represents true.

_@overrides_ interface Comparable&lt;Bool&gt;

### `static vint compare(vbool x, vbool y)`

compares two primitive vbool type values.

### `static RBool valueOf(RString str)`

returns a Bool object containing the bool value true if the string value, ignoring case, equals “true”. All other values, including nullref, evaluates to false.

### `static RBool valueOf(vbool val)`

returns a Bool object containing the given boolean value

### `static vbool parse(RString str)`

returns the boolean value true if the string value, ignoring case, equals "true". All other values, including nullref, evaluates to false.

### Protected member functions

### `virtual void readObject(io::RObjectInputStream s)`

reads the Bool object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Bool&gt;

### `virtual void writeObject(io::RObjectOutputStream s)`

writes the Bool object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Bool&gt;
