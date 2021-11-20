class Long final<br/>
aro::Object **&lt;-** aro::Number **&lt;-** aro::Long<br/>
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
virtual double doubleValue()
returns the represented numeric value as a double. This may involve rounding.
_@overrides_ class Number

virtual bool equals(RObject obj)
returns true if and only if type_of&lt;Long&gt;(obj) returns true and the long integer values of both are equal.
_@overrides_ class Object

virtual int compareTo(RLong num)
compares this Long object with the specified Long object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than the specified Long object.
_@overrides_ interface Comparable&lt;Long&gt;

static RLong valueOf(long val)
returns a Long object containing the given long integer value

static long parse(RString str)
returns the long integer value represented by the String str.
_@throws_ ArgumentException: string parameter is incorrectly formatted.

static RLong valueOf(RString str)
returns a Long object containing the long value represented by the given String.
_@throws_ ArgumentException: string parameter is incorrectly formatted.

Protected member functions:
virtual void readObject(io::RObjectInputStream s)
reads the Long object’s properties from the specified ObjectInputStream.
_@throws_ IOException: error occurred while reading from stream.
_@overrides_ interface io::Streamable&lt;Long&gt;

virtual void writeObject(io::RObjectOutputStream s)
writes the Long object’s properties to the specified ObjectOutputStream.
_@throws_ IOException: error occurred while writing to the stream.
_@overrides_ interface io::Streamable&lt;Long&gt;
