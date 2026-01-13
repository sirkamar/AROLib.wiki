# class StringBuilder

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::MutableString_ **&lt;-** _aro::StringBuilder_

**Implements interfaces:**  
aro::io::Streamable&lt;aro::StringBuilder&gt;

using RStringBuilder = Ref&lt;StringBuilder&gt;

## <!-- horizontal separator -->

class **`StringBuilder`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`MutableString`](aro-MutableString)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **`Streamable <`[`StringBuilder`](aro-StringBuilder)`>`**

A `StringBuilder` is a mutable sequence of characters. A string
builder is like a `String`, but can be modified. This class provides
an API compatible with `StringBuffer`, but with no guarantee of
synchronization. This class is designed for use by a single thread.
This class should generally be used in preference to `StringBuffer`,
as it supports all of the same operations but it is faster, as it
performs no synchronization.

## Public Constructors

### **StringBuilder()**

Initializes a new empty string builder with a default capacity.

### **StringBuilder(vint capacity)**

Initializes a new empty string builder with the specified capacity.

**_@Throws_** [ArgumentException](aro-ArgumentException): if the capacity argument is less than 0.

### **StringBuilder([RString](aro-String) str)**

Initializes a new string builder with the contents of the specified string. The initial capacity is the default capacity plus the length of the string.

### **[RStringBuilder](aro-StringBuilder) append(vchar c)**

Appends the string representation of the argument.

### **[RStringBuilder](aro-StringBuilder) append(vint i)**

Appends the string representation of the argument.

### **[RStringBuilder](aro-StringBuilder) append(vbool b)**

Appends the string representation of the argument.

### **[RStringBuilder](aro-StringBuilder) append(vlong l)**

Appends the string representation of the argument.

### **[RStringBuilder](aro-StringBuilder) append(vfloat f)**

Appends the string representation of the argument.

### **[RStringBuilder](aro-StringBuilder) append(vshort s)**

Appends the string representation of the argument.

### **[RStringBuilder](aro-StringBuilder) append(vdouble d)**

Appends the string representation of the argument.

### **[RStringBuilder](aro-StringBuilder) append([RObject](aro-Object) obj)**

Appends the string representation of the argument.

### **[RStringBuilder](aro-StringBuilder) append([RString](aro-String) str)**

Appends the specified string to this character sequence.

### **[RStringBuilder](aro-StringBuilder) append([RArray](aro-Array)&lt;vchar&gt; arr)**

Appends the string representation of the char array argument to this sequence.

### **[RStringBuilder](aro-StringBuilder) append(RStringBuilder sb)**

Appends the contents of the specified StringBuilder to this sequence.

### **[RStringBuilder](aro-StringBuilder) append([RArray](aro-Array)&lt;vchar&gt; arr, vint offset, vint len)**

Appends the string representation of a subarray of the char array argument to this sequence.

**_@Throws_** [IndexException](aro-IndexException): if offset < 0 or len < 0 or offset+len > str-&gt;length

### **[RStringBuilder](aro-StringBuilder) insert(vint index, vint i)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is invalid.

### **[RStringBuilder](aro-StringBuilder) insert(vint index, vbool b)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is invalid.

### **[RStringBuilder](aro-StringBuilder) insert(vint index, vchar c)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is invalid.

### **[RStringBuilder](aro-StringBuilder) insert(vint index, vlong l)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is invalid.

### **[RStringBuilder](aro-StringBuilder) insert(vint index, vfloat f)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is invalid.

### **[RStringBuilder](aro-StringBuilder) insert(vint index, vshort s)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is invalid.

### **[RStringBuilder](aro-StringBuilder) insert(vint index, vdouble d)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is invalid.

### **[RStringBuilder](aro-StringBuilder) insert(vint index, [RObject](aro-Object) obj)**

Inserts the string representation of the argument into this character sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is invalid.

### **[RStringBuilder](aro-StringBuilder) insert(vint index, [RString](aro-String) str)**

Inserts the string argument into this character sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is invalid.

### **[RStringBuilder](aro-StringBuilder) insert(vint index, [RArray](aro-Array)&lt;vchar&gt; arr)**

Inserts the string representation of the array argument into this sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is invalid.

### **[RStringBuilder](aro-StringBuilder) insert(vint index, [RArray](aro-Array)&lt;vchar&gt; arr, vint offset, vint len)**

Inserts the string representation of a subarray of the array argument into this sequence.

**_@Throws_** [IndexException](aro-IndexException): if index is negative or greater than length(), or offset or len are negative, or (offset+len) is greater than str-&gt;length.

### **[RStringBuilder](aro-StringBuilder) remove(vint start, vint end)**

Removes the characters in a substring of this sequence.

**_@Throws_** [IndexException](aro-IndexException): if start is negative, greater than length(), or greater than end.

### **[RStringBuilder](aro-StringBuilder) removeCharAt(vint index)**

Removes the char at the specified position in this sequence.

**_@Throws_** [IndexException](aro-IndexException): if the index is negative or greater than or equal to length().

### **[RStringBuilder](aro-StringBuilder) replace(vint start, vint end, [RString](aro-String) str)**

Replaces the characters in a substring of this sequence with characters in the specified string.

**_@Throws_** [IndexException](aro-IndexException): if start or end is negative, greater than length(), or start is greater than end.

### **vint indexOf([RString](aro-String) str)**

Returns the index within this character sequence of the first occurrence of the specified substring.

### **vint indexOf([RString](aro-String) str, vint fromIndex)**

Returns the index within this character sequence of the first occurrence of the specified substring, starting at the specified index.

**_@Throws_** [IndexException](aro-IndexException): if fromIndex is less than zero, or greater than the length of this object.

### **vint lastIndexOf([RString](aro-String) str)**

Returns the index within this character sequence of the rightmost occurrence of the specified substring.

### **vint lastIndexOf([RString](aro-String) str, vint fromIndex)**

Returns the index within this character sequence of the rightmost occurrence of the specified substring, starting at the specified index.

**_@Throws_** [IndexException](aro-IndexException): if fromIndex is less than zero, or greater than the length of this object.

### **[RStringBuilder](aro-StringBuilder) reverse()**

Causes this character sequence to be replaced by the reverse of the sequence.

### **[RString](aro-String) toString()**

Returns a string representing the data in this sequence. A new String object is allocated and initialized to contain the character sequence currently represented by this object. This string is then returned. Subsequent changes to this sequence do not affect the contents of the string.

**_@Overrides_** [toString](aro-MutableString#rstring-tostring--0) in class [MutableString](aro-MutableString)

### **void readObject(io:[RObject](aro-Object)InputStream is)**

Reads the state of the string builder from a stream

**_@Throws_** IOException: error occurred while reading from stream.  
**_@Overrides_** readObject in interface io::Streamable&lt;[StringBuilder](aro-StringBuilder)&gt;

### **void writeObject(io:[RObject](aro-Object)OutpoutStream os)**

Writes the state of the string builder to a stream

**_@Throws_** IOException: error occurred while writing to the stream.  
**_@Overrides_** writeObject in interface io::Streamable&lt;[StringBuilder](aro-StringBuilder)&gt;
