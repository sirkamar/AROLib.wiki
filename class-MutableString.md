**class MutableString** [abstract]<br/>
_aro::Object_ **&lt;-** _aro::MutableString_

The abstract class MutableString implements a modifiable string whose length and contents can be changed by certain function calls. It is the base class of the StringBuilder and StringBuffer classes.

**Public member functions:**<br/>
`int length()`<br/>
Returns the length (character count).

<br/>

`int capacity()`<br/>
Returns the current capacity. The capacity is the amount of storage available for newly inserted characters, beyond which the internal storage will be resized.

<br/>

`void ensureCapacity(int minCapacity)`<br/>
Ensures that the capacity is at least equal to the specified minimum. If the current capacity is less than the argument, then a new internal array is allocated with greater capacity. If the _minCapacity_ argument is nonpositive, this function takes no action and simply returns.

<br/>

`void trimToSize()`<br/>
Attempts to reduce storage used for the character sequence. If the buffer is larger than necessary to hold its current sequence of characters, then it may be resized to be more space efficient.

<br/>

`void setLength(int newLength)`<br/>
Sets the length of the character sequence. If the _newLength_ argument is less than the current length, the length is changed to the specified length. If the _newLength_ argument is greater than or equal to the current length, sufficient null characters ('\0') are appended so that length becomes the _newLength_ argument.

_@throws_ IndexException: if the newLength argument is negative.

<br/>

`char charAt(int index)`<br/>
Returns the char value in this sequence at the specified index.

_@throws_ IndexException: if index is negative or greater than or equal to length().

<br/>

`void setCharAt(int index, char ch)`<br/>
Sets the character at the specified index to _ch_.

_@throws_ IndexException: if index is negative or greater than or equal to length().

<br/>

`void getChars(int srcBegin, int srcEnd, RArray<char> dst, int dstBegin)`<br/>
Characters are copied from this sequence into the destination character array _dst_.

_@throws_ IndexException: if any of the following is true: <br/>
- srcBegin is negative
- dstBegin is negative
- the srcBegin argument is greater than the srcEnd argument.
- srcEnd is greater than thisref-&gt;length()
- dstBegin+srcEnd-srcBegin is greater than dst-&gt;length

<br/>

`RMutableString append(char c)`<br/>
Appends the string representation of the argument.

<br/>

`RMutableString append(int i)`<br/>
Appends the string representation of the argument.

<br/>

`RMutableString append(bool b)`<br/>
Appends the string representation of the argument.

<br/>

`RMutableString append(long l)`<br/>
Appends the string representation of the argument.

<br/>

`RMutableString append(float f)`<br/>
Appends the string representation of the argument.

<br/>

`RMutableString append(short s)`<br/>
Appends the string representation of the argument.

<br/>

`RMutableString append(double d)`<br/>
Appends the string representation of the argument.

<br/>

`RMutableString append(RObject obj)`<br/>
Appends the string representation of the argument.

<br/>

`RMutableString append(RString str)`<br/>
Appends the specified string to this character sequence.

<br/>

`RMutableString append(RArray<char> arr)`<br/>
Appends the string representation of the char array argument to this sequence.

<br/>

`RMutableString append(RMutableString sb)`<br/>
Appends the string representation of the argument.

<br/>

`RMutableString append(RArray<char> arr, int offset, int len)`<br/>
Appends the string representation of a subarray of the char array argument to this sequence.

_@throws_ IndexException: if offset < 0 or len < 0 or offset+len > str-&gt;length

<br/>

`RMutableString insert(int index, int i)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RMutableString insert(int index, bool b)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RMutableString insert(int index, char c)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RMutableString insert(int index, long l)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RMutableString insert(int index, float f)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RMutableString insert(int index, short s)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RMutableString insert(int index, double d)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RMutableString insert(int index, RObject obj)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RMutableString insert(int index, RString str)`<br/>
Inserts the string argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RMutableString insert(int index, RArray<char> arr)`<br/>
Inserts the string representation of the array argument into this sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RMutableString insert(int index, RArray<char> arr, int offset, int len)`<br/>
Inserts the string representation of a subarray of the array argument into this sequence.

_@throws_ IndexException: if index is negative or greater than length(), or offset or len are negative, or (offset+len) is greater than str-&gt;length.

<br/>

`RMutableString remove(int start, int end)`<br/>
Removes the characters in a substring of this sequence.

_@throws_ IndexException: if start is negative, greater than length(), or greater than end.

<br/>

`RMutableString removeCharAt(int index)`<br/>
Removes the char at the specified position in this sequence.

_@throws_ IndexException: if the index is negative or greater than or equal to length().

<br/>

`RMutableString replace(int start, int end, RString str)`<br/>
Replaces the characters in a substring of this sequence with characters in the specified string.

_@throws_ IndexException: if start or end is negative, greater than length(), or start is greater than end.

<br/>

`RString substring(int start, int end)`<br/>
Returns a new string that contains a subsequence of characters currently contained in this character sequence. The substring includes the character at the specified index _start_ and up to the character at index _end_-1.

_@throws_ IndexException: if start or end are negative or greater than length(), or start is greater than end.

<br/>

`RString substring(int start)`<br/>
Returns a new string that contains a subsequence of characters currently contained in this character sequence. The substring includes the character at the specified index _start_ and up to the character at length-1.

_@throws_ IndexException: if start is less than zero, or greater than the length of this object.

<br/>

`int indexOf(RString str)`<br/>
Returns the index within this character sequence of the first occurrence of the specified substring.

<br/>

`int indexOf(RString str, int fromIndex)`<br/>
Returns the index within this character sequence of the first occurrence of the specified substring, starting at the specified index.

_@throws_ IndexException: if fromIndex is less than zero, or greater than the length of this object.

<br/>

`int lastIndexOf(RString str)`<br/>
Returns the index within this character sequence of the rightmost occurrence of the specified substring.

<br/>

`int lastIndexOf(RString str, int fromIndex)`<br/>
Returns the index within this character sequence of the rightmost occurrence of the specified substring, starting at the specified index.

_@throws_ IndexException: if fromIndex is less than zero, or greater than the length of this object.

<br/>

`RMutableString reverse()`<br/>
Causes this character sequence to be replaced by the reverse of the sequence.

<br/>

`RString toString() = 0`<br/>
Returns a string representing the data in this sequence. A new {@code String} object is allocated and initialized to contain the character sequence currently represented by this object. This string is then returned. Subsequent changes to this sequence do not affect the contents of the string.

<br/>

**Protected member functions:**<br/>
`MutableString(int capacity)`<br/>
Initializes a new instance of a MutableString.
