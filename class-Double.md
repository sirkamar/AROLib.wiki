**class Double final**<br/>
_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Double_<br/>
Implements Interfaces: aro::Cloneable&lt;aro::Double&gt;, aro::Comparable&lt;aro::Double&gt;, aro::io::Streamable&lt;aro::Double&gt;

The class Double is an object wrapper class for the native 64-bit double type. The class enables the programmer to use the double data where an object data type is required by wrapping the double value in a Double object.

**Public member functions:**<br/>
`Double()`<br/>
creates a Double object with the value zero (0.0)

<br/>

`Double(double val)`<br/>
creates a Double object with the given value

<br/>

`Double(RDouble val)`<br/>
creates a Double object with the same value as val.

<br/>

`virtual int hashCode()`<br/>
returns the hash code for this Double

_@overrides_ class Object

<br/>

`virtual RString toString()`<br/>
returns the String representation of the stored numeric value.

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
returns true if and only if type_of&lt;Double&gt;(obj) returns true and the double values of both are equal.

_@overrides_ class Object

<br/>

`virtual int compareTo(RDouble num)`<br/>
compares this Double object with the specified Double object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than the specified Double object.

_@overrides_ interface Comparable&lt;Double&gt;

<br/>

`static RDouble valueOf(double val)`<br/>
returns a Double object containing the given double value

<br/>

`static double parse(RString str)`<br/>
returns the double value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

<br/>

`static RDouble valueOf(RString str)`<br/>
returns a Double object containing the value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

<br/>

**Protected member functions:**<br/>
`virtual void readObject(io::RObjectInputStream s)`<br/>
reads the Double object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Double&gt;

<br/>

`virtual void writeObject(io::RObjectOutputStream s)`<br/>
writes the Double object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Double&gt;
