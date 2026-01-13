# class Char

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Char_

**Implements Interfaces:**  
aro::Comparable&lt;aro::Char&gt;, aro::io::Streamable&lt;aro::Char&gt;

using RChar = Ref&lt;Char&gt;

## <!-- horizontal separator -->

class **`Char`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-Comparable)`<`[`Char`](aro-Char)`>`**, **`Streamable <`[`Char`](aro-Char)`>`**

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

**_@Overrides_** [hashCode](aro-Object#virtual-vint-hashcode) in class [Object](aro-Object)

### **virtual vchar charValue()**

returns the primitive `vchar` value represented by this `Char` object.

### **virtual [RString](aro-String) toString()**

returns the `String` representation of the character value, i.e. a
1-character string

**_@Overrides_** [toString](aro-Object#virtual-rstring-tostring) in class [Object](aro-Object)

### **virtual vbool equals([RObject](aro-Object) obj)**

returns `true` if and only if _`type_of<Char>(obj)`_ returns `true` and
the character values of both are equal.

**_@Overrides_** [equals](aro-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-Object)

### **virtual vint compareTo([RChar](aro-Char)  c)**

returns the lexicographical difference between the char value of this
`Char` object and another.

**_@Overrides_** [compareTo](aro-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-Comparable)&lt;[Char](aro-Char)&gt;

### **static vint compare(vchar x, vchar y)**

returns the value `0` if `x == y`; a value less than `0` if `x < y`; and
a value greater than `0` if `x > y`.

### **static [RChar](aro-Char) valueOf(vchar val)**

returns a Char object containing the given character value. If a
new `Char` instance is not specfically required, this function
should generally be used in preference to the constructor
[Char(vchar)](aro-Char#static-rchar-valueofvchar-val), as this
function is likely to yield significantly better space and time
performance by caching frequently requested values.

This function will always cache values in the range `\u007F`
to `\u0127`, inclusive, but may also cache other values
outside of this range.

### **static [RChar](aro-Char) valueOf([RString](aro-String) str)**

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

### **virtual void readObject(io::RObjectInputStream s)**

reads the Char object’s properties from the specified ObjectInputStream.

**_@Throws_** IOException: error occurred while reading from stream.  
**_@Overrides_** readObject in interface io::Streamable&lt;[Char](aro-Char)&gt;

### **virtual void writeObject(io::RObjectOutputStream s)**

writes the Char object’s properties to the specified ObjectOutputStream.

**_@Throws_** IOException: error occurred while writing to the stream.  
**_@Overrides_** writeObject in interface io::Streamable&lt;[Char](aro-Char)&gt;
