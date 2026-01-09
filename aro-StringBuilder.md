# class StringBuilder

_aro::Object_ **&lt;-** _aro::MutableString_ **&lt;-** _aro::StringBuilder_

**Implements interfaces:** aro::io::Streamable&lt;aro::StringBuilder&gt;

A StringBuilder is a mutable sequence of characters. A string builder is like a String, but can be modified. This class provides an API compatible with StringBuffer, but with no guarantee of synchronization. This class is designed for use by a single thread. This class should generally be used in preference to StringBuffer, as it supports all of the same operations but it is faster, as it performs no synchronization.

## Public member functions

### `StringBuilder()`

Initializes a new empty string builder with a default capacity.

### `StringBuilder(vint capacity)`

Initializes a new empty string builder with the specified capacity.

_@throws_ ArgumentException: if the capacity argument is less than 0.

### `StringBuilder(RString str)`

Initializes a new string builder with the contents of the specified string. The initial capacity is the default capacity plus the length of the string.

### `RStringBuilder append(vchar c)`

Appends the string representation of the argument.

### `RStringBuilder append(vint i)`

Appends the string representation of the argument.

### `RStringBuilder append(vbool b)`

Appends the string representation of the argument.

### `RStringBuilder append(vlong l)`

Appends the string representation of the argument.

### `RStringBuilder append(vfloat f)`

Appends the string representation of the argument.

### `RStringBuilder append(vshort s)`

Appends the string representation of the argument.

### `RStringBuilder append(vdouble d)`

Appends the string representation of the argument.

### `RStringBuilder append(RObject obj)`

Appends the string representation of the argument.

### `RStringBuilder append(RString str)`

Appends the specified string to this character sequence.

### `RStringBuilder append(RArray<vchar> arr)`

Appends the string representation of the char array argument to this sequence.

### `RStringBuilder append(RStringBuilder sb)`

Appends the contents of the specified StringBuilder to this sequence.

### `RStringBuilder append(RArray<vchar> arr, vint offset, vint len)`

Appends the string representation of a subarray of the char array argument to this sequence.

_@throws_ IndexException: if offset < 0 or len < 0 or offset+len > str-&gt;length

### `RStringBuilder insert(vint index, vint i)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RStringBuilder insert(vint index, vbool b)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RStringBuilder insert(vint index, vchar c)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RStringBuilder insert(vint index, vlong l)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RStringBuilder insert(vint index, vfloat f)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RStringBuilder insert(vint index, vshort s)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RStringBuilder insert(vint index, vdouble d)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RStringBuilder insert(vint index, RObject obj)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RStringBuilder insert(vint index, RString str)`

Inserts the string argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RStringBuilder insert(vint index, RArray<vchar> arr)`

Inserts the string representation of the array argument into this sequence.

_@throws_ IndexException: if the index is invalid.

### `RStringBuilder insert(vint index, RArray<vchar> arr, vint offset, vint len)`

Inserts the string representation of a subarray of the array argument into this sequence.

_@throws_ IndexException: if index is negative or greater than length(), or offset or len are negative, or (offset+len) is greater than str-&gt;length.

### `RStringBuilder remove(vint start, vint end)`

Removes the characters in a substring of this sequence.

_@throws_ IndexException: if start is negative, greater than length(), or greater than end.

### `RStringBuilder removeCharAt(vint index)`

Removes the char at the specified position in this sequence.

_@throws_ IndexException: if the index is negative or greater than or equal to length().

### `RStringBuilder replace(vint start, vint end, RString str)`

Replaces the characters in a substring of this sequence with characters in the specified string.

_@throws_ IndexException: if start or end is negative, greater than length(), or start is greater than end.

### `vint indexOf(RString str)`

Returns the index within this character sequence of the first occurrence of the specified substring.

### `vint indexOf(RString str, vint fromIndex)`

Returns the index within this character sequence of the first occurrence of the specified substring, starting at the specified index.

_@throws_ IndexException: if fromIndex is less than zero, or greater than the length of this object.

### `vint lastIndexOf(RString str)`

Returns the index within this character sequence of the rightmost occurrence of the specified substring.

### `vint lastIndexOf(RString str, vint fromIndex)`

Returns the index within this character sequence of the rightmost occurrence of the specified substring, starting at the specified index.

_@throws_ IndexException: if fromIndex is less than zero, or greater than the length of this object.

### `RStringBuilder reverse()`

Causes this character sequence to be replaced by the reverse of the sequence.

### `RString toString()`

Returns a string representing the data in this sequence. A new String object is allocated and initialized to contain the character sequence currently represented by this object. This string is then returned. Subsequent changes to this sequence do not affect the contents of the string.

### `void readObject(io:RObjectInputStream is)`

Reads the state of the string builder from a stream

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;StringBuilder&gt;

### `void writeObject(io:RObjectOutpoutStream os)`

Writes the state of the string builder to a stream

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;StringBuilder&gt;
