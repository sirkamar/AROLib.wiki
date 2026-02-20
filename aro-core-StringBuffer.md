# class StringBuffer

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::MutableString_ **&lt;-** _aro::StringBuffer_

**Implements interfaces:**  
aro::io::Streamable&lt;aro::StringBuffer&gt;

using RStringBuffer = Ref&lt;StringBuffer&gt;

## <!-- horizontal separator -->

class **`StringBuffer`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`MutableString`](aro-core-MutableString)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Streamable`](aro-io-Streamable)`<`[`StringBuffer`](aro-core-StringBuffer)`>`**

A StringBuffer is a thread-safe, mutable sequence of characters.
A string buffer is like a `String`, but can be modified. String
buffers are safe for use by multiple threads as the member functions
are synchronized as necessary so that all the operations on any
particular instance behave as if they occur in sequential order.
The `StringBuilder` class should generally be used in preference to
this one, as it supports all of the same operations but it is faster,
as it performs no synchronization.

## Public Constructors

### **StringBuffer()**

Initializes a new empty string buffer with a default capacity.

### **StringBuffer(vint capacity)**

Initializes a new empty string buffer with the specified capacity.

**_@Throws_** [ArgumentException](aro-core-ArgumentException): if the capacity argument is less than 0.

### **StringBuffer([RString](aro-core-String) str)**

Initializes a new string buffer with the contents of the specified string. The initial capacity is the default capacity plus the length of the string.

## Public Member Functions

### **vint length()**

Returns the length (character count).

### **vint capacity()**

Returns the current capacity. The capacity is the amount of storage available for newly inserted characters, beyond which the internal storage will be resized.

### **void ensureCapacity(vint minCapacity)**

Ensures that the capacity is at least equal to the specified minimum. If the current capacity is less than the argument, then a new internal array is allocated with greater capacity. If the _minCapacity_ argument is nonpositive, this function takes no action and simply returns.

### **void trimToSize()**

Attempts to reduce storage used for the character sequence. If the buffer is larger than necessary to hold its current sequence of characters, then it may be resized to be more space efficient.

### **void setLength(vint newLength)**

Sets the length of the character sequence. If the _newLength_ argument is less than the current length, the length is changed to the specified length. If the _newLength_ argument is greater than or equal to the current length, sufficient null characters ('\0') are appended so that length becomes the _newLength_ argument.

**_@Throws_** [IndexException](aro-core-IndexException): if the newLength argument is negative.

### **vchar charAt(vint index)**

Returns the char value in this sequence at the specified index.

**_@Throws_** [IndexException](aro-core-IndexException): if index is negative or greater than or equal to length().

### **void setCharAt(vint index, vchar ch)**

Sets the character at the specified index to _ch_.

**_@Throws_** [IndexException](aro-core-IndexException): if index is negative or greater than or equal to length().

### **void getChars(vint srcBegin, vint srcEnd, [RArray](aro-core-Array)&lt;vchar&gt; dst, vint dstBegin)**

Characters are copied from this sequence into the destination character array _dst_.

**_@Throws_** [IndexException](aro-core-IndexException): if any of the following is true:

- srcBegin is negative
- dstBegin is negative
- the srcBegin argument is greater than the srcEnd argument.
- srcEnd is greater than thisref-&gt;length()
- dstBegin+srcEnd-srcBegin is greater than dst-&gt;length

### **[RStringBuffer](aro-core-StringBuffer) append(vchar c)**

Appends the string representation of the argument.

### **[RStringBuffer](aro-core-StringBuffer) append(vint i)**

Appends the string representation of the argument.

### **[RStringBuffer](aro-core-StringBuffer) append(vbool b)**

Appends the string representation of the argument.

### **[RStringBuffer](aro-core-StringBuffer) append(vlong l)**

Appends the string representation of the argument.

### **[RStringBuffer](aro-core-StringBuffer) append(vfloat f)**

Appends the string representation of the argument.

### **[RStringBuffer](aro-core-StringBuffer) append(vshort s)**

Appends the string representation of the argument.

### **[RStringBuffer](aro-core-StringBuffer) append(vdouble d)**

Appends the string representation of the argument.

### **[RStringBuffer](aro-core-StringBuffer) append(RObject obj)**

Appends the string representation of the argument.

### **[RStringBuffer](aro-core-StringBuffer) append([RString](aro-core-String) str)**

Appends the specified string to this character sequence.

### **[RStringBuffer](aro-core-StringBuffer) append([RArray](aro-core-Array)&lt;vchar&gt; arr)**

Appends the string representation of the char array argument to this sequence.

### **[RStringBuffer](aro-core-StringBuffer) append([RStringBuffer](aro-core-StringBuffer) sb)**

Appends the contents of the specified StringBuffer to this sequence.

### **[RStringBuffer](aro-core-StringBuffer) append([RArray](aro-core-Array)&lt;vchar&gt; arr, vint offset, vint len)**

Appends the string representation of a subarray of the char array argument to this sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if offset < 0 or len < 0 or offset+len > str-&gt;length

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, vint i)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is invalid.

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, vbool b)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is invalid.

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, vchar c)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is invalid.

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, vlong l)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is invalid.

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, vfloat f)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is invalid.

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, vshort s)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is invalid.

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, vdouble d)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is invalid.

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, RObject obj)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is invalid.

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, [RString](aro-core-String) str)**

Inserts the string argument into this character sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is invalid.

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, [RArray](aro-core-Array)&lt;vchar&gt; arr)**

Inserts the string representation of the array argument into this sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is invalid.

### **[RStringBuffer](aro-core-StringBuffer) insert(vint index, [RArray](aro-core-Array)&lt;vchar&gt; arr, vint offset, vint len)**

Inserts the string representation of a subarray of the array argument into this sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if index is negative or greater than length(), or offset or len are negative, or (offset+len) is greater than str-&gt;length.

### **[RStringBuffer](aro-core-StringBuffer) remove(vint start, vint end)**

Removes the characters in a substring of this sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if start is negative, greater than length(), or greater than end.

### **[RStringBuffer](aro-core-StringBuffer) removeCharAt(vint index)**

Removes the char at the specified position in this sequence.

**_@Throws_** [IndexException](aro-core-IndexException): if the index is negative or greater than or equal to length().

### **[RStringBuffer](aro-core-StringBuffer) replace(vint start, vint end, [RString](aro-core-String) str)**

Replaces the characters in a substring of this sequence with characters in the specified string.

**_@Throws_** [IndexException](aro-core-IndexException): if start or end is negative, greater than length(), or start is greater than end.

### **[RString](aro-core-String) substring(vint start, vint end)**

Returns a new string that contains a subsequence of characters currently contained in this character sequence. The substring includes the character at the specified index _start_ and up to the character at index _end_-1.

**_@Throws_** [IndexException](aro-core-IndexException): if start or end are negative or greater than length(), or start is greater than end.

### **[RString](aro-core-String) substring(vint start)**

Returns a new string that contains a subsequence of characters currently contained in this character sequence. The substring includes the character at the specified index _start_ and up to the character at length-1.

**_@Throws_** [IndexException](aro-core-IndexException): if start is less than zero, or greater than the length of this object.

### **vint indexOf([RString](aro-core-String) str)**

Returns the index within this character sequence of the first occurrence of the specified substring.

### **vint indexOf([RString](aro-core-String) str, vint fromIndex)**

Returns the index within this character sequence of the first occurrence of the specified substring, starting at the specified index.

**_@Throws_** [IndexException](aro-core-IndexException): if fromIndex is less than zero, or greater than the length of this object.

### **vint lastIndexOf([RString](aro-core-String) str)**

Returns the index within this character sequence of the rightmost occurrence of the specified substring.

### **vint lastIndexOf([RString](aro-core-String) str, vint fromIndex)**

Returns the index within this character sequence of the rightmost occurrence of the specified substring, starting at the specified index.

**_@Throws_** [IndexException](aro-core-IndexException): if fromIndex is less than zero, or greater than the length of this object.

### **[RStringBuffer](aro-core-StringBuffer) reverse()**

Causes this character sequence to be replaced by the reverse of the sequence.

### **[RString](aro-core-String) toString()**

Returns a string representing the data in this sequence. A new String object is allocated and initialized to contain the character sequence currently represented by this object. This string is then returned. Subsequent changes to this sequence do not affect the contents of the string.

**_@Overrides_** [toString](aro-core-MutableString#rstring-tostring--0) in class [MutableString](aro-core-MutableString)

### **virtual void readObject(io:RObjectInputStream in)**

Reads the state of the string buffer from a stream

**_@Throws_** [IOException](aro-io-IOException): error occurred while reading from stream.  
**_@Overrides_** [readObject](aro-io-Streamable#virtual-void-readobjectrobjectinputstream-in--0) in interface [Streamable](aro-io-Streamable)&lt;[StringBuffer](aro-core-StringBuffer)&gt;

### **virtual void writeObject(io:RObjectOutpoutStream out)**

Writes the state of the string buffer to a stream

**_@Throws_** [IOException](aro-io-IOException): error occurred while writing to the stream.  
**_@Overrides_** [writeObject](aro-io-Streamable#virtual-void-writeobjectrobjectoutputstream-out--0) in interface [Streamable](aro-io-Streamable)&lt;[StringBuffer](aro-core-StringBuffer)&gt;
