**class Int final**<br/>
_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Int_<br/>
Implements Interfaces: aro::Cloneable&lt;aro::Int&gt;, aro::Comparable&lt;aro::Int&gt;, aro::io::Streamable&lt;aro::Int&gt;

The class Int is an object wrapper class for the native 32-bit integer type. The class enables the programmer to use integer data where an object data type is required by wrapping the integer value in an Int object.

**Public data members:**<br/>
`static const int MAX_VALUE`<br/>
the largest value that an integer can be set (i.e. 2<sup>31</sup>-1)

<br/>

`static const int MIN_VALUE`<br/>
the smallest value that an integer can be set (i.e. -2<sup>31</sup>)

<br/>

**Public member functions:**<br/>
`Int(int val)`<br/>
creates an Int object with the given int value

<br/>

`Int(RString val)`<br/>
creates an Int object with the integer value represented by the string argument.

<br/>

`virtual int hashCode()`<br/>
returns the hash code for this Int

_@overrides_ class Object

<br/>

`virtual RString toString()`<br/>
returns the String representation of the stored numeric value.

_@overrides_ class Object

<br/>

`virtual int intValue()`<br/>
returns the represented numeric value as an integer.

_@overrides_ class Number

<br/>

`virtual long longValue()`<br/>
returns the represented numeric value as a long integer.

_@overrides_ class Number

<br/>

`virtual float floatValue()`<br/>
returns the represented numeric value as a float.

_@overrides_ class Number

<br/>

`virtual double doubleValue()`<br/>
returns the represented numeric value as a double. This may involve rounding.

_@overrides_ class Number

<br/>

`virtual int compareTo(RInt num)`<br/>
compares the numeric value of this Int object with the numeric value of the given Int object for order. The function returns -1, 0, or 1 if the value of this Int object is less than, equal to, or greater than the given Int object.

_@overrides_ interface Comparable&lt;Int&gt;

<br/>

`virtual bool equals(RObject obj)`<br/>
returns true if and only if type_of&lt;Int&gt;(obj) returns true and the integer values of both are equal

_@overrides_ class Object

<br/>

`static RInt valueOf(int val)`<br/>
returns an Int object containing the given integer value

<br/>

`static int parse(RString str)`<br/>
returns the integer value represented by the String str.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

<br/>

`static RInt valueOf(RString str)`<br/>
returns an Int object containing the integer value represented by the String str.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

<br/>

**Protected member functions:**<br/>
`virtual void readObject(io::RObjectInputStream s)`<br/>
reads the Int object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Int&gt;

<br/>

`virtual void writeObject(io::RObjectOutputStream s)`<br/>
writes the Int object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Int&gt;
