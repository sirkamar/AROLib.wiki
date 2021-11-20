**class Char final**<br/>
_aro::Object_ &lt;- _aro::Char_<br/>
Implements Interfaces: aro::Cloneable&lt;aro::Char&gt;, aro::Comparable&lt;aro::Char&gt;, aro::io::Streamable&lt;aro::Char&gt;

The class Char is an object wrapper class for the native 16-bit char type. The class enables the programmer to use character data where an object data type is required by wrapping the character value in a Char object.

**Public data members:**<br/>
`static const char MAX_VALUE`<br/>
the largest value that a char can be set (i.e. 0x00)

<br/>

`static const char MIN_VALUE`<br/>
the smallest value that a char can be set (i.e. 0x7F)

**Public member functions:**<br/>
`Char(char val)`<br/>
creates a Char object representing the given character value

<br/>

`virtual int hashCode()`<br/>
returns the hash code for this Char object
	
_@overrides_ class Object

<br/>

`virtual char charValue()`<br/>
returns the Char object’s character value

<br/>

`virtual RString toString()`<br/>
returns the String representation of the character value, i.e. a 1-character string

_@overrides_ class Object

<br/>

`virtual bool equals(RObject obj)`<br/>
returns true if and only if type_of&lt;Char&gt;(obj) returns true and the character values of both are equal.

_@overrides_ class Object

<br/>

`virtual int compareTo(RChar  c)`<br/>
returns the lexicographical difference between the char value of this Char object and another.

_@overrides_ interface Comparable&lt;Char&gt;

<br/>

`static int compare(char x, char y)`<br/>
returns the value 0 if x == y; a value less than 0 if x &lt; y; and a value greater than 0 if x &gt; y.

<br/>

`static RChar valueOf(char val)`<br/>
returns a Char object containing the given character value

<br/>

`static RChar valueOf(RString str)`<br/>
returns a Char object containing the character value represented by the String str.

<br/>

`static bool isLetterOrDigit(char val)`<br/>
returns true if specified character is an alphanumeric character.

<br/>

`static bool isHexDigit(char val)`<br/>
returns true if specified character is a hexadecimal digit.

<br/>

`static bool isLetter(char val)`<br/>
returns true if specified character is an alphabetic character.

<br/>

`static bool isDigit(char val)`<br/>
returns true if specified character is a numeric character.

<br/>

`static bool isPunctuation(char val)`<br/>
returns true if the specified character is a punctuation character.

<br/>

`static bool isWhiteSpace(char val)`<br/>
returns true if the specified character is a white space character.

<br/>

`static bool isPrinting(char val)`<br/>
returns true if the specified character is a printing character.

<br/>

`static bool isControl(char val)`<br/>
returns true if the specified character is a control character.

<br/>

`static bool isLowerCase(char val)`<br/>
returns true if the specified character is a lowercase character.

<br/>

`static bool isUpperCase(char val)`<br/>
returns true if the specified character is an uppercase character.

<br/>

`static char toLowerCase(char val)`<br/>
converts to and returns the lowercase form of the specified character.

<br/>

`static char toUpperCase(char val)`<br/>
converts to and returns the uppercase form of the specified character.

<br/>

**Protected member functions:**<br/>
`virtual void readObject(io::RObjectInputStream s)`<br/>
reads the Char object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Char&gt;

<br/>

`virtual void writeObject(io::RObjectOutputStream s)`<br/>
writes the Char object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Char&gt;
