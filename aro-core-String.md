# class String

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::String_

**Implements interfaces:**  
aro::Comparable&lt;aro::String&gt;, aro::io::Streamable&lt;aro::String&gt;

using RString = Ref&lt;String&gt;

## <!-- horizontal separator -->

class **`String`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-core-Object)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-core-Comparable)`<`[`String`](aro-core-String)`>`**, **[`Streamable`](aro-io-Streamable)`<`[`String`](aro-core-String)`>`**

The class `String` encapsulates character array based strings
including string literals. All `String` objects are immutable
(i.e. cannot be changed once created). All functions that return
a `String` actually return a new `String` object containing the
expected adjustments, while the original `String` object remains
unchanged. For the purposes of efficiency and performance, where
many string manipulations are to be carried out, it may be more
prudent to use an instance of class `StringBuilder` or `StringBuffer`.

## Public Constructors

### **String()**

constructs a newly allocated instance of an empty string, i.e. "".
Use of this constructor is unnecessary in practice as `String` objects
are immutable.

### **String([RString](aro-core-String) str)**

constructs a newly allocated instance of a `String` with the same
sequence of characters as the specified string argument. Unless an
explicit copy is needed, the use of this constructor is unnecessary
as `String` objects are immutable.

### **String([RStringBuffer](aro-core-StringBuffer) str)**

constructs a newly allocated instance of a new string that contains
the same sequence of characters currently contained in the string
buffer argument

### **String([RStringBuilder](aro-core-StringBuilder) str)**

constructs a newly allocated instance of a new `String` that contains
the sequence of characters currently contained in the string builder
argument

### **String([RArray](aro-core-Array)&lt;vchar&gt; value)**

constructs a newly allocated instance of a new `String` so that it
represents the sequence of characters currently contained in the
character array argument. The contents of the character array are
copied therefore subsequent modification of the character array
does not affect the newly created string.

### **String([RArray](aro-core-Array)&lt;vchar&gt; value, vint offset, vint count)**

constructs a newly allocated instance of a new `String` that contains
characters from a sub-array of the character array argument. The
offset argument is the index of the first character of the sub-array
and the count argument specifies the length of the sub-array. The
contents of the sub-array are copied therefore subsequent modification
of the character array does not affect the newly created string.

## Public Member Functions

### **[RString](aro-core-String) trim()**

Returns a new `String` object with all leading and trailing white space
characters removed

### **virtual vint length()**

returns the length of the string

### **virtual vint hashCode()**

returns the hash code for this string. (The hash value of the empty
string is zero.)

**_@Overrides_** [hashCode](aro-core-Object#virtual-vint-hashcode) in class [Object](aro-core-Object)

### **virtual [RString](aro-core-String) toString()**

returns this string

**_@Overrides_** [toString](aro-core-Object#virtual-rstring-tostring) in class [Object](aro-core-Object)

### **virtual [RString](aro-core-String) toLowerCase()**

converts all characters in the string to lowercase

### **virtual [RString](aro-core-String) toUppercase()**

converts all characters in the string to uppercase

### **virtual vchar charAt(vint pos)**

returns the character at the index of the string, denoted by pos.

**_@Throws_** [IndexException](aro-core-IndexException): string index is out of bounds.

### **virtual vint indexOf(vchar ch)**

returns the index of the first occurrence of the given char in the
string or -1 if the char is not found

### **virtual vint indexOf(vchar ch, vint off)**

returns the index of the first occurrence of the given character in
the string starting from a given offset. Returns -1 if not found.

**_@Throws_** [IndexException](aro-core-IndexException): string index is out of bounds.

### **virtual [RString](aro-core-String) replace(vchar oldCh, vchar newCh)**

replaces each occurrence of oldCh in the string with newCh

### **virtual vint lastIndexOf(vchar ch)**

returns the index of the last occurrence of the given char in the
string or -1 if the char is not found

### **virtual vint lastIndexOf(vchar ch, vint off)**

returns the index of the last occurrence of the given character in
the string starting from a given offset. Returns -1 if the character is not found.

**_@Throws_** [IndexException](aro-core-IndexException): string index is out of bounds.

### **virtual [RString](aro-core-String) substring(vint from)**

returns a string containing characters in this string from given
index to the end.

**_@Throws_** [IndexException](aro-core-IndexException): string index, from, is out of bounds.

### **virtual [RString](aro-core-String) substring(vint from, vint end)**

returns a string containing characters in this string starting from
a given index up to, but excluding, an ending index.

**_@Throws_** [IndexException](aro-core-IndexException): a string index is out of bounds.

### **virtual [RString](aro-core-String) concat([RString](aro-core-String) str)**

returns a string containing the concatenated value of this string and
another.

### **virtual vbool equals([RObject](aro-core-Object) obj)**

returns `true` if and only if `obj` is not null and _`type_of<String>(obj)`_ returns `true` and the character values of both strings are the same.

**_@Overrides_** [equals](aro-core-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-core-Object)

### **virtual vint compareTo([RString](aro-core-String) str)**

Compares two strings lexicographically. The comparison is based on
the ASCII (or Unicode) value of each character in the strings. The
character sequence represented by this String object is compared
lexicographically to the character sequence represented by the
argument string. The result is a negative integer if this `String`
object lexicographically precedes the argument string, positive
integer if this String object lexicographically follows the argument
string, or zero if the strings are equal.

**_@Overrides_** [compareTo](aro-core-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-core-Comparable)&lt;[String](aro-core-String)&gt;

### **virtual vbool endsWith([RString](aro-core-String) str)**

returns true if this string ends with the character sequence in the
given string.

### **virtual vbool startsWith([RString](aro-core-String) str)**

returns true if this string starts with the character sequence in the
given string.

### **virtual vbool startsWith([RString](aro-core-String) str, vint offset)**

returns true if this string starts with the character sequence in the
given string beginning comparison from the given index.

### **virtual vbool contentEquals([RStringBuffer](aro-core-StringBuffer) str)**

Returns true if and only if this String represents the same sequence
of characters as the specified StringBuffer

**_@Throws_** [NullException](aro-NullException): if the specified string buffer is null

### **virtual vbool equalsIgnoreCase([RString](aro-core-String) str)**

Compares this String to another String, ignoring case considerations.
Two strings are considered equal if they are of the same length, and
corresponding characters in the two strings are equal, ignoring case.

### **virtual vint compareToIgnoreCase([RString](aro-core-String) str)**

Compares two strings lexicographically, ignoring case differences.
This function returns an integer whose sign is similar to that
returned by calling _`compareTo`_ with strings where case differences
have been eliminated by calling
_`Char::toLowerCase(Char::toUpperCase(character))`_
on each character.

### **virtual void getChars(vint srcBegin, vint srcEnd, [RArray](aro-core-Array)&lt;vchar&gt; dst, vint dstBegin)**

Copies characters from this string into the destination character
array.

**_@Throws_** [IndexException](aro-core-IndexException): if any of the following is true:

- srcBegin is negative,
- srcBegin is greater than srcEnd,
- srcEnd is greater that string length,
- dstBegin is negative,
- dstBegin+(srcEnd-srcBegin) is larger than dst->length

### **virtual vbool regionMatches(vint toffset, [RString](aro-core-String) other, vint ooffset, vint count)**

Checks if two string regions are equal by comparing a substring of
this `String` object to a substring of the argument “other”. The
result is `true` if these substrings represent identical character
sequences. The result is `false` if and only if at least one of the
following is true:

- toffset is negative.
- ooffset is negative.
- toffset+count is greater than the length of this String object.
- ooffset+count is greater than the length of the other argument.
- There is some nonnegative integer k less than count such that:  
  _`this->charAt(toffset+k) != other->charAt(ooffset+k)`_

### **virtual [RArray](aro-core-Array)&lt;vchar&gt; toCharArray()**

converts this string to a newly allocated character array whose
length is the length of this string and whose contents are
initialized to contain the character sequence represented by this
string.

### **static [RString](aro-core-String) valueOf(vint val)**

returns the string representation of the given integer value

### **static [RString](aro-core-String) valueOf(vbool val)**

returns the string “true” if `val` is `true` or “false” if `val` is `false`

### **static [RString](aro-core-String) valueOf(vchar val)**

returns the string representation of the given character value

### **static [RString](aro-core-String) valueOf(vlong val)**

returns the string representation of the given long integer value

### **static [RString](aro-core-String) valueOf(vfloat val)**

returns the string representation of the given floating point value

### **static [RString](aro-core-String) valueOf(vshort val)**

returns the string representation of the given short integer value

### **static [RString](aro-core-String) valueOf(vdouble val)**

returns the string representation of the given double floating point value

### **static [RString](aro-core-String) valueOf([RObject](aro-core-Object) val)**

returns the string representation of the given object instance

## Protected member functions

### **virtual void readObject([RObjectInputStream](aro-io-ObjectInputStream) in)**

reads the string’s properties from the specified ObjectInputStream.

**_@Throws_** io::IOException: error occurred while reading from the stream  
**_@Overrides_** [readObject](aro-io-Streamable#virtual-void-readobjectrobjectinputstream-in--0) in interface [Streamable](aro-io-Streamable)&lt;[String](aro-core-String)&gt;

### **virtual void writeObject([RObjectOutputStream](aro-io-ObjectOutputStream) out)**

writes the string’s properties to the specified ObjectOutputStream.

**_@Throws_** io::IOException: error occurred while writing to the stream  
**_@Overrides_** [writeObject](aro-io-Streamable#virtual-void-writeobjectrobjectoutputstream-out--0) in interface [Streamable](aro-io-Streamable)&lt;[String](aro-core-String)&gt;
