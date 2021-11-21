**class StringBuilder**<br/>
_aro::Object_ **&lt;-** _aro::MutableString_ **&lt;-** _aro::StringBuilder_<br/>
Implements interfaces: aro::io::Streamable&lt;aro::StringBuilder&gt;

A StringBuilder is a mutable sequence of characters. A string builder is like a String, but can be modified. This class provides an API compatible with StringBuffer, but with no guarantee of synchronization. This class is designed for use by a single thread. This class should generally be used in preference to StringBuffer, as it supports all of the same operations but it is faster, as it performs no synchronization.

**Public member functions:**<br/>
`StringBuilder()`<br/>
Initializes a new empty string builder with a default capacity.

<br/>

`StringBuilder(int capacity)`<br/>
Initializes a new empty string builder with the specified capacity.

_@throws_ ArgumentException: if the capacity argument is less than 0.

<br/>

`StringBuilder(RString str)`<br/>
Initializes a new string builder with the contents of the specified string. The initial capacity is the default capacity plus the length of the string.

<br/>

`RStringBuilder append(char c)`<br/>
Appends the string representation of the argument.

<br/>

`RStringBuilder append(int i)`<br/>
Appends the string representation of the argument.

<br/>

`RStringBuilder append(bool b)`<br/>
Appends the string representation of the argument.

<br/>

`RStringBuilder append(long l)`<br/>
Appends the string representation of the argument.

<br/>

`RStringBuilder append(float f)`<br/>
Appends the string representation of the argument.

<br/>

`RStringBuilder append(short s)`<br/>
Appends the string representation of the argument.

<br/>

`RStringBuilder append(double d)`<br/>
Appends the string representation of the argument.

<br/>

`RStringBuilder append(RObject obj)`<br/>
Appends the string representation of the argument.

<br/>

`RStringBuilder append(RString str)`<br/>
Appends the specified string to this character sequence.

<br/>

`RStringBuilder append(RArray<char> arr)`<br/>
Appends the string representation of the char array argument to this sequence.

<br/>

`RStringBuilder append(RStringBuilder sb)`<br/>
Appends the contents of the specified StringBuilder to this sequence.

<br/>

`RStringBuilder append(RArray<char> arr, int offset, int len)`<br/>
Appends the string representation of a subarray of the char array argument to this sequence.

_@throws_ IndexException: if offset < 0 or len < 0 or offset+len > str-&gt;length

<br/>

`RStringBuilder insert(int index, int i)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RStringBuilder insert(int index, bool b)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RStringBuilder insert(int index, char c)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RStringBuilder insert(int index, long l)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RStringBuilder insert(int index, float f)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RStringBuilder insert(int index, short s)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RStringBuilder insert(int index, double d)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RStringBuilder insert(int index, RObject obj)`<br/>
Inserts the string representation of the argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RStringBuilder insert(int index, RString str)`<br/>
Inserts the string argument into this character sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RStringBuilder insert(int index, RArray<char> arr)`<br/>
Inserts the string representation of the array argument into this sequence.

_@throws_ IndexException: if the index is invalid.

<br/>

`RStringBuilder insert(int index, RArray<char> arr, int offset, int len)`<br/>
Inserts the string representation of a subarray of the array argument into this sequence.

_@throws_ IndexException: if index is negative or greater than length(), or offset or len are negative, or (offset+len) is greater than str-&gt;length.

<br/>

`RStringBuilder remove(int start, int end)`<br/>
Removes the characters in a substring of this sequence.

_@throws_ IndexException: if start is negative, greater than length(), or greater than end.

<br/>

`RStringBuilder removeCharAt(int index)`<br/>
Removes the char at the specified position in this sequence.

_@throws_ IndexException: if the index is negative or greater than or equal to length().

<br/>

`RStringBuilder replace(int start, int end, RString str)`<br/>
Replaces the characters in a substring of this sequence with characters in the specified string.

_@throws_ IndexException: if start or end is negative, greater than length(), or start is greater than end.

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

`RStringBuilder reverse()`<br/>
Causes this character sequence to be replaced by the reverse of the sequence.

<br/>

`RString toString()`<br/>
Returns a string representing the data in this sequence. A new String object is allocated and initialized to contain the character sequence currently represented by this object. This string is then returned. Subsequent changes to this sequence do not affect the contents of the string.

<br/>

`void readObject(io:RObjectInputStream is)`<br/>
Reads the state of the string builder from a stream

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;StringBuilder&gt;

<br/>

`void writeObject(io:RObjectOutpoutStream os)`<br/>
Writes the state of the string builder to a stream

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;StringBuilder&gt;
