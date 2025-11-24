# class MutableString [abstract]

_aro::Object_ **&lt;-** _aro::MutableString_

The abstract class MutableString implements a modifiable string whose length and contents can be changed by certain function calls. It is the base class of the StringBuilder and StringBuffer classes.

## Public member functions

### `vint length()`

Returns the length (character count).

### `vint capacity()`

Returns the current capacity. The capacity is the amount of storage available for newly inserted characters, beyond which the internal storage will be resized.

### `void ensureCapacity(vint minCapacity)`

Ensures that the capacity is at least equal to the specified minimum. If the current capacity is less than the argument, then a new internal array is allocated with greater capacity. If the _minCapacity_ argument is nonpositive, this function takes no action and simply returns.

### `void trimToSize()`

Attempts to reduce storage used for the character sequence. If the buffer is larger than necessary to hold its current sequence of characters, then it may be resized to be more space efficient.

### `void setLength(vint newLength)`

Sets the length of the character sequence. If the _newLength_ argument is less than the current length, the length is changed to the specified length. If the _newLength_ argument is greater than or equal to the current length, sufficient null characters ('\0') are appended so that length becomes the _newLength_ argument.

_@throws_ IndexException: if the newLength argument is negative.

### `vchar charAt(vint index)`

Returns the char value in this sequence at the specified index.

_@throws_ IndexException: if index is negative or greater than or equal to length().

### `void setCharAt(vint index, vchar ch)`

Sets the character at the specified index to _ch_.

_@throws_ IndexException: if index is negative or greater than or equal to length().

### `void getChars(vint srcBegin, vint srcEnd, RArray<vchar> dst, vint dstBegin)`

Characters are copied from this sequence into the destination character array _dst_.

_@throws_ IndexException: if any of the following is true:

- srcBegin is negative
- dstBegin is negative
- the srcBegin argument is greater than the srcEnd argument.
- srcEnd is greater than thisref-&gt;length()
- dstBegin+srcEnd-srcBegin is greater than dst-&gt;length

### `RMutableString append(vchar c)`

Appends the string representation of the argument.

### `RMutableString append(vint i)`

Appends the string representation of the argument.

### `RMutableString append(vbool b)`

Appends the string representation of the argument.

### `RMutableString append(vlong l)`

Appends the string representation of the argument.

### `RMutableString append(vfloat f)`

Appends the string representation of the argument.

### `RMutableString append(vshort s)`

Appends the string representation of the argument.

### `RMutableString append(vdouble d)`

Appends the string representation of the argument.

### `RMutableString append(RObject obj)`

Appends the string representation of the argument.

### `RMutableString append(RString str)`

Appends the specified string to this character sequence.

### `RMutableString append(RArray<vchar> arr)`

Appends the string representation of the char array argument to this sequence.

### `RMutableString append(RMutableString sb)`

Appends the string representation of the argument.

### `RMutableString append(RArray<vchar> arr, vint offset, vint len)`

Appends the string representation of a subarray of the char array argument to this sequence.

_@throws_ IndexException: if offset < 0 or len < 0 or offset+len > str-&gt;length

### `RMutableString insert(vint index, vint i)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RMutableString insert(vint index, vbool b)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RMutableString insert(vint index, vchar c)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RMutableString insert(vint index, vlong l)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RMutableString insert(vint index, vfloat f)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RMutableString insert(vint index, vshort s)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RMutableString insert(vint index, vdouble d)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RMutableString insert(vint index, RObject obj)`

Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RMutableString insert(vint index, RString str)`

Inserts the string argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

### `RMutableString insert(vint index, RArray<vchar> arr)`

Inserts the string representation of the array argument into this sequence.

_@throws_ IndexException: if the index is invalid.

### `RMutableString insert(vint index, RArray<vchar> arr, vint offset, vint len)`

Inserts the string representation of a subarray of the array argument into this sequence.

_@throws_ IndexException: if index is negative or greater than length(), or offset or len are negative, or (offset+len) is greater than str-&gt;length.

### `RMutableString remove(vint start, vint end)`

Removes the characters in a substring of this sequence.

_@throws_ IndexException: if start is negative, greater than length(), or greater than end.

### `RMutableString removeCharAt(vint index)`

Removes the char at the specified position in this sequence.

_@throws_ IndexException: if the index is negative or greater than or equal to length().

### `RMutableString replace(vint start, vint end, RString str)`

Replaces the characters in a substring of this sequence with characters in the specified string.

_@throws_ IndexException: if start or end is negative, greater than length(), or start is greater than end.

### `RString substring(vint start, vint end)`

Returns a new string that contains a subsequence of characters currently contained in this character sequence. The substring includes the character at the specified index _start_ and up to the character at index _end_-1.

_@throws_ IndexException: if start or end are negative or greater than length(), or start is greater than end.

### `RString substring(vint start)`

Returns a new string that contains a subsequence of characters currently contained in this character sequence. The substring includes the character at the specified index _start_ and up to the character at length-1.

_@throws_ IndexException: if start is less than zero, or greater than the length of this object.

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

### `RMutableString reverse()`

Causes this character sequence to be replaced by the reverse of the sequence.

### `RString toString() = 0`

Returns a string representing the data in this sequence. A new `String` object is allocated and initialized to contain the character sequence currently represented by this object. This string is then returned. Subsequent changes to this sequence do not affect the contents of the string.

## Protected member functions

### `MutableString(vint capacity)`

Initializes a new instance of a MutableString.
