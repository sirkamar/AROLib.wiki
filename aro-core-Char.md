# class Char

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Char_

**Implements Interfaces:**  
aro::Comparable&lt;aro::Char&gt;, aro::io::Streamable&lt;aro::Char&gt;

using RChar = Ref&lt;Char&gt;

## <!-- horizontal separator -->

class **`Char`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-core-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-core-Comparable)`<`[`Char`](aro-core-Char)`>`**, **[`Streamable`](aro-io-Streamable)`<`[`Char`](aro-core-Char)`>`**

The class `Char` is an immutable object wrapper class for the primitive `vchar` type. The class enables the programmer to use character data where an object data type is required by wrapping the character value in a Char object.

## Public data members

### **static const vchar MAX_VALUE`

the largest value that a `vchar` can be set (i.e. 0x7F)

### **static const vchar MIN_VALUE`

the smallest value that a `vchar` can be set (i.e. 0x00)

## Public Constructors

### **Char(vchar val)**

constructs a newly allocated instance of a `Char` object representing the given character value

## Public Member Functions

### **virtual vint hashCode()**

returns the hash code for this `Char` object

**_@Overrides_** [hashCode](aro-core-Object#virtual-vint-hashcode) in class [Object](aro-core-Object)

### **virtual vchar charValue()**

returns the primitive `vchar` value represented by this `Char` object.

### **virtual [RString](aro-core-String) toString()**

returns the `String` representation of the character value, i.e. a
1-character string

**_@Overrides_** [toString](aro-core-Object#virtual-rstring-tostring) in class [Object](aro-core-Object)

### **virtual vbool equals([RObject](aro-core-Object) obj)**

returns `true` if and only if _`type_of<Char>(obj)`_ returns `true` and
the character values of both are equal.

**_@Overrides_** [equals](aro-core-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-core-Object)

### **virtual vint compareTo([RChar](aro-core-Char)  c)**

returns the lexicographical difference between the char value of this
`Char` object and another.

**_@Overrides_** [compareTo](aro-core-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-core-Comparable)&lt;[Char](aro-core-Char)&gt;

### **static vint compare(vchar x, vchar y)**

returns the value `0` if `x == y`; a value less than `0` if `x < y`; and
a value greater than `0` if `x > y`.

### **static [RChar](aro-core-Char) valueOf(vchar val)**

returns a Char object containing the given character value. If a
new `Char` instance is not specfically required, this function
should generally be used in preference to the constructor
[Char(vchar)](aro-core-Char#static-rchar-valueofvchar-val), as this
function is likely to yield significantly better space and time
performance by caching frequently requested values.

This function will always cache values in the range `\u007F`
to `\u0127`, inclusive, but may also cache other values
outside of this range.

### **static [RChar](aro-core-Char) valueOf([RString](aro-core-String) str)**

returns a `Char` object containing the character value represented by
the provided `String` object.

### **static vbool isLetterOrDigit(vchar val)**

returns `true` if specified character is an alphanumeric character.

### **static vbool isHexDigit(vchar val)**

returns `true` if specified character is a hexadecimal digit.

### **static vbool isLetter(vchar val)**

returns `true` if specified character is an alphabetic character.

### **static vbool isDigit(vchar val)**

returns `true` if specified character is a numeric character.

### **static vbool isPunctuation(vchar val)**

returns `true` if the specified character is a punctuation character.

### **static vbool isWhiteSpace(vchar val)**

returns `true` if the specified character is a white space character.

### **static vbool isPrinting(vchar val)**

returns `true` if the specified character is a printing character.

### **static vbool isControl(vchar val)**

returns `true` if the specified character is a control character.

### **static vbool isLowerCase(vchar val)**

returns `true` if the specified character is a lowercase character.

### **static vbool isUpperCase(vchar val)**

returns `true` if the specified character is an uppercase character.

### **static vchar toLowerCase(vchar val)**

converts to and returns the lowercase form of the specified character.

### **static vchar toUpperCase(vchar val)**

converts to and returns the uppercase form of the specified character.

## Protected member functions

### **virtual void readObject([RObjectInputStream](aro-io-ObjectInputStream) in)**

reads the Char object’s properties from the specified ObjectInputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while reading from stream.  
**_@Overrides_** [readObject](aro-io-Streamable#virtual-void-readobjectrobjectinputstream-in--0) in interface [Streamable](aro-io-Streamable)&lt;[Char](aro-core-Char)&gt;

### **virtual void writeObject([RObjectOutputStream](aro-io-ObjectOutputStream) out)**

writes the Char object’s properties to the specified ObjectOutputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while writing to the stream.  
**_@Overrides_** [writeObject](aro-io-Streamable#virtual-void-writeobjectrobjectoutputstream-out--0) in interface [Streamable](aro-io-Streamable)&lt;[Char](aro-core-Char)&gt;
