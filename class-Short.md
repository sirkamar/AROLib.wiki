**class Short final**<br/>
_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Short_<br/>
Implements Interfaces: aro::Cloneable&lt;aro::Short&gt;, aro::Comparable&lt;aro::Short&gt;, aro::io::Streamable&lt;aro::Short&gt;

The class Short is an object wrapper class for the native 16-bit short type. The class enables the programmer to use short data where an object data type is required by wrapping the short value in a Short object.

**Public data members:**<br/>
`static const short MAX_VALUE`<br/>
the largest value that a short can be set (i.e. 2<sup>15</sup>-1)

<br/>

`static const short MIN_VALUE`<br/>
the smallest value that a short can be set (i.e. -2<sup>15</sup>)

<br/>

**Public member functions:**<br/>
`Short(short val)`<br/>
creates a Short object with the given short value

<br/>

`Short(RString str)`<br/>
creates a Short object with the short value represented by the string argument.

<br/>

`virtual int intValue()`<br/>
returns the represented numeric value as an integer.

_@overrides_ class Number

<br/>

`virtual int hashCode()`<br/>
returns the hash code for this Short object

_@overrides_ class Object

<br/>

`virtual RString toString()`<br/>
returns the string representation of the stored value.

_@overrides_ class Object

<br/>

`virtual short shortValue()`<br/>
returns the represented numeric value as a short.

_@overrides_ class Number

<br/>

`virtual long longValue()`<br/>
returns the represented numeric value as a long.

_@overrides_ class Number

<br/>

`virtual float floatValue()`<br/>
returns the represented numeric value as a float.

_@overrides_ class Number

<br/>

`virtual double doubleValue()`<br/>
returns the represented numeric value as a double.

_@overrides_ class Number

<br/>

`virtual bool equals(RObject obj)`<br/>
returns true if and only if type_of&lt;Short&gt;(obj) returns true and the numeric values of both are equal

_@overrides_ class Object

<br/>

`virtual int compareTo(RShort num)`<br/>
compares this Short object with the given Short object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than, respectively, the value of given Short object.

_@overrides_ interface Comparable&lt;Short&gt;

<br/>

`static RShort valueOf(RString str)`<br/>
returns a Short object containing the short value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

<br/>

`static RShort valueOf(short val)`<br/>
returns a Short object containing the given short value

<br/>

`static short parse(RString str)`<br/>
returns the short value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

<br/>

**Protected member functions:**<br/>
`virtual void readObject(io::RObjectInputStream s)`<br/>
reads the Short object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Short&gt;

<br/>

`virtual void writeObject(io::RObjectOutputStream s)`<br/>
writes the Short object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Short&gt;

