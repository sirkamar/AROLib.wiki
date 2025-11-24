# class Char final

_aro::Object_ **&lt;-** _aro::Char_

**Implements Interfaces:** aro::Cloneable&lt;aro::Char&gt;, aro::Comparable&lt;aro::Char&gt;, aro::io::Streamable&lt;aro::Char&gt;

The class Char is an object wrapper class for the primitive vchar type. The class enables the programmer to use character data where an object data type is required by wrapping the character value in a Char object.

## Public data members

### `static const vchar MAX_VALUE`

the largest value that a vchar can be set (i.e. 0x7F)

### `static const vchar MIN_VALUE`

the smallest value that a vchar can be set (i.e. 0x00)

## Public member functions

### `Char(vchar val)`

creates a Char object representing the given character value

### `virtual vint hashCode()`

returns the hash code for this Char object

_@overrides_ class Object

### `virtual vchar charValue()`

returns the Char object’s character value

### `virtual RString toString()`

returns the String representation of the character value, i.e. a 1-character string

_@overrides_ class Object

### `virtual vbool equals(RObject obj)`

returns true if and only if type_of&lt;Char&gt;(obj) returns true and the character values of both are equal.

_@overrides_ class Object

### `virtual vint compareTo(RChar  c)`

returns the lexicographical difference between the char value of this Char object and another.

_@overrides_ interface Comparable&lt;Char&gt;

### `static vint compare(vchar x, vchar y)`

returns the value 0 if x == y; a value less than 0 if x &lt; y; and a value greater than 0 if x &gt; y.

### `static RChar valueOf(vchar val)`

returns a Char object containing the given character value

### `static RChar valueOf(RString str)`

returns a Char object containing the character value represented by the String str.

### `static vbool isLetterOrDigit(vchar val)`

returns true if specified character is an alphanumeric character.

### `static vbool isHexDigit(vchar val)`

returns true if specified character is a hexadecimal digit.

### `static vbool isLetter(vchar val)`

returns true if specified character is an alphabetic character.

### `static vbool isDigit(vchar val)`

returns true if specified character is a numeric character.

### `static vbool isPunctuation(vchar val)`

returns true if the specified character is a punctuation character.

### `static vbool isWhiteSpace(vchar val)`

returns true if the specified character is a white space character.

### `static vbool isPrinting(vchar val)`

returns true if the specified character is a printing character.

### `static vbool isControl(vchar val)`

returns true if the specified character is a control character.

### `static vbool isLowerCase(vchar val)`

returns true if the specified character is a lowercase character.

### `static vbool isUpperCase(vchar val)`

returns true if the specified character is an uppercase character.

### `static vchar toLowerCase(vchar val)`

converts to and returns the lowercase form of the specified character.

### `static vchar toUpperCase(vchar val)`

converts to and returns the uppercase form of the specified character.

## Protected member functions

### `virtual void readObject(io::RObjectInputStream s)`

reads the Char object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Char&gt;

### `virtual void writeObject(io::RObjectOutputStream s)`

writes the Char object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Char&gt;
