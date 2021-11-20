**class Long final**<br/>
_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Long_<br/>
Implemented Interfaces: aro::Cloneable&lt;aro::Long&gt;, aro::Comparable&lt;aro::Long&gt;, aro::io::Streamable&lt;aro::Long&gt;

The class Long is an object wrapper class for the native 64-bit long integer type. The class enables the programmer to use the long integer data where an object data type is required by wrapping the long integer value in a Long object.

**Public data members:**<br/>
`static const long MAX_VALUE`<br/>
the largest value that a long integer can be set (i.e. 2<sup>63</sup>-1)

<br/>

`static const long MIN_VALUE`<br/>
the smallest value that a long integer can be set (i.e. -2<sup>63</sup>)

<br/>

**Public member functions:**<br/>
`Long(long val)`<br/>
creates a Long object with the given value

<br/>

`Long(RString val)`<br/>
creates a Long object with the value represented by the string argument.

<br/>

`virtual int hashCode()`<br/>
returns the hash code for this Long

_@overrides_ class Object

<br/>

`virtual RString toString()`<br/>
returns the string representation of the stored numeric value.

_@overrides_ class Object

<br/>

`virtual int intValue()`<br/>
returns the represented numeric value as an integer. This may involve rounding or truncation.

_@overrides_ class Number

<br/>

`virtual long longValue()`<br/>
returns the represented numeric value as a long integer. This may involve rounding or truncation.

_@overrides_ class Number

<br/>

`virtual float floatValue()`<br/>
returns the represented numeric value as a float. This may involve rounding.

_@overrides_ class Number

<br/>

`virtual double doubleValue()`<br/>
returns the represented numeric value as a double. This may involve rounding.

_@overrides_ class Number

<br/>

`virtual bool equals(RObject obj)`<br/>
returns true if and only if type_of&lt;Long&gt;(obj) returns true and the long integer values of both are equal.

_@overrides_ class Object

<br/>

`virtual int compareTo(RLong num)`<br/>
compares this Long object with the specified Long object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than the specified Long object.

_@overrides_ interface Comparable&lt;Long&gt;

<br/>

`static RLong valueOf(long val)`<br/>
returns a Long object containing the given long integer value

<br/>

`static long parse(RString str)`<br/>
returns the long integer value represented by the String str.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

<br/>

`static RLong valueOf(RString str)`<br/>
returns a Long object containing the long value represented by the given String.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

<br/>

**Protected member functions:**<br/>
`virtual void readObject(io::RObjectInputStream s)`<br/>
reads the Long object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Long&gt;

<br/>

`virtual void writeObject(io::RObjectOutputStream s)`<br/>
writes the Long object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Long&gt;
