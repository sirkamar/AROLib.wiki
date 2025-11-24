# class String final

_aro::Object_ **&lt;-** _aro::String_

**Implements interfaces:** aro::Cloneable&lt;aro::String&gt;, aro::Comparable&lt;aro::String&gt;, aro::io::Streamable&lt;aro::String&gt;

The String class encapsulates native character array strings including string literals. All string objects are immutable (i.e. cannot be changed once created). All functions that return a string actually return a new string object containing the expected adjustments, while the original string object remains unchanged. For the purposes of efficiency and performance, where many string manipulations are to be carried out, it may be more prudent to use an instance of class StringBuilder or StringBuffer.

## Public member functions

### `String()`

creates an empty string, i.e. "". Use of this constructor is unnecessary in practice as String objects are immutable.

### `String(RString str)`

Creates a string with the same sequence of characters as the specified string argument. Unless an explicit copy is needed, the use of this constructor is unnecessary as String objects are immutable.

### `String(RStringBuffer str)`

Creates a new string that contains the same sequence of characters currently contained in the string buffer argument

### `String(RStringBuilder str)`

Creates a new string that contains the sequence of characters currently contained in the string builder argument

### `String(RArray<vchar> value)`

Creates a new String so that it represents the sequence of characters currently contained in the character array argument. The contents of the character array are copied therefore subsequent modification of the character array does not affect the newly created string.

### `String(RArray<vchar> value, vint offset, vint count)`

Creates a new String that contains characters from a sub-array of the character array argument. The offset argument is the index of the first character of the sub-array and the count argument specifies the length of the sub-array. The contents of the sub-array are copied therefore subsequent modification of the character array does not affect the newly created string.

### `RString trim()`

Returns a new string with all leading and trailing white space characters removed

### `virtual vint length()`

returns the length of the string

### `virtual vint hashCode()`

returns the hash code for this string. (The hash value of the empty string is zero.)

_@overrides_ class Object

### `virtual RObject clone()`

Creates and returns a new String object referring to the same sequence of characters as this string.

_@overrides_ class Object

### `virtual RString toString()`

returns this string

_@overrides_ class Object

### `virtual RString toLowerCase()`

converts all characters in the string to lowercase

### `virtual RString toUppercase()`

converts all characters in the string to uppercase

### `virtual vchar charAt(vint pos)`

returns the character at the index of the string, denoted by pos.

_@throws_ IndexException: string index is out of bounds.

### `virtual vint indexOf(vchar ch)`

returns the index of the first occurrence of the given char in the string or -1 if the char is not found

### `virtual vint indexOf(vchar ch, vint off)`

returns the index of the first occurrence of the given character in the string starting from a given offset. Returns -1 if not found.

_@throws_ IndexException: string index is out of bounds.

### `virtual RString replace(vchar oldCh, vchar newCh)`

replaces each occurrence of oldCh in the string with newCh

### `virtual vint lastIndexOf(vchar ch)`

returns the index of the last occurrence of the given char in the string or -1 if the char is not found

### `virtual vint lastIndexOf(vchar ch, vint off)`

returns the index of the last occurrence of the given character in the string starting from a given offset. Returns -1 if the character is not found.

_@throws_ IndexException: string index is out of bounds.

### `virtual RString substring(vint from)`

returns a string containing characters in this string from given index to the end.

_@throws_ IndexException: string index, from, is out of bounds.

### `virtual RString substring(vint from, vint end)`

returns a string containing characters in this string starting from a given index up to, but excluding, an ending index.

_@throws_ IndexException: a string index is out of bounds.

### `virtual RString concat(RString str)`

returns a string containing the concatenated value of this string and another.

### `virtual vbool equals(RObject obj)`

returns true if and only if obj is not null and obj->isTypeOf&lt;String&gt;() returns true and the character values of both strings are the same.

_@overrides_ class Object

### `virtual vint compareTo(RString str)`

Compares two strings lexicographically. The comparison is based on the ASCII (or Unicode) value of each character in the strings. The character sequence represented by this String object is compared lexicographically to the character sequence represented by the argument string. The result is a negative integer if this String object lexicographically precedes the argument string, positive integer if this String object lexicographically follows the argument string, or zero if the strings are equal.

_@overrides_ interface Comparable&lt;String&gt;

### `virtual vbool endsWith(RString str)`

returns true if this string ends with the character sequence in the given string.

### `virtual vbool startsWith(RString str)`

returns true if this string starts with the character sequence in the given string.

### `virtual vbool startsWith(RString str, vint offset)`

returns true if this string starts with the character sequence in the given string beginning comparison from the given index.

### `virtual vbool contentEquals(RStringBuffer str)`

Returns true if and only if this String represents the same sequence of characters as the specified StringBuffer

_@throws_ NullException: if the specified string buffer is null

### `virtual vbool equalsIgnoreCase(RString str)`

Compares this String to another String, ignoring case considerations. Two strings are considered equal if they are of the same length, and corresponding characters in the two strings are equal, ignoring case.

### `virtual vint compareToIgnoreCase(RString str)`

Compares two strings lexicographically, ignoring case differences. This function returns an integer whose sign is similar to that returned by calling _compareTo_ with strings where case differences have been eliminated by calling _Char::toLowerCase(Char::toUpperCase(character))_ on each character.

### `virtual void getChars(vint srcBegin, vint srcEnd, RArray<vchar> dst, vint dstBegin)`

Copies characters from this string into the destination character array.

_@throws_ IndexException: if any of the following is true:

- srcBegin is negative,
- srcBegin is greater than srcEnd,
- srcEnd is greater that string length,
- dstBegin is negative,
- dstBegin+(srcEnd-srcBegin) is larger than dst->length

### `virtual vbool regionMatches(vint toffset, RString other, vint ooffset, vint count)`

Checks if two string regions are equal by comparing a substring of this String object to a substring of the argument “other”. The result is true if these substrings represent identical character sequences. The result is false if and only if at least one of the following is true:

- toffset is negative.
- ooffset is negative.
- toffset+count is greater than the length of this String object.
- ooffset+count is greater than the length of the other argument.
- There is some nonnegative integer k less than count such that: _this->charAt(toffset+k) != other->charAt(ooffset+k)_

### `virtual RArray<vchar> toCharArray()`

converts this string to a newly allocated character array whose length is the length of this string and whose contents are initialized to contain the character sequence represented by this string.

### `static RString valueOf(vint val)`

returns the string representation of the given integer

### `static RString valueOf(vbool b)`

returns the string “true” if b is true or “false” if b is false

### `static RString valueOf(vchar ch)`

returns the string representation of the given character

### `static RString valueOf(vlong val)`

returns the string representation of the given long integer

### `static RString valueOf(vfloat val)`

returns the string representation of the given floating point

### `static RString valueOf(vshort val)`

returns the string representation of the given short integer

### `static RString valueOf(vdouble val)`

returns the string representation of the given double floating point

### `static RString valueOf(RObject val)`

returns the string representation of the given object derived instance

## Protected member functions

### `virtual void readObject(io::RObjectInputStream s)`

reads the string’s properties from the specified ObjectInputStream.

_@throws_ io::IOException: error occurred while reading from the stream<br/>
_@overrides_ interface io::Streamable&lt;String&gt;

### `virtual void writeObject(io::RObjectOutputStream s)`

writes the string’s properties to the specified ObjectOutputStream.

_@throws_ io::IOException: error occurred while writing to the stream<br/>
_@overrides_ interface io::StreamType&lt;String&gt;
