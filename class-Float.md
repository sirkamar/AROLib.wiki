**class Float final**<br/>
_aro::Object_ **&lt;-** _aro::Number_ **&lt;-** _aro::Float_<br/>
Implements Interfaces: aro::Cloneable&lt;aro::Float&gt;, aro::Comparable&lt;aro::Float&gt;, aro::io::Streamable&lt;aro::Float&gt;

The class Float is an object wrapper class for the native 32-bit float type. The class enables the programmer to use the float data where an object data type is required by wrapping the float value in a Float object.

**Public member functions:**<br/>
`Float()`<br/>
creates a Float object with the value zero (0.0)

<br/>

`Float(float val)`<br/>
creates a Float object with the given value

<br/>

`Float(RFloat val)`<br/>
creates a Float object with the same value as val

<br/>

`virtual int hashCode()`<br/>
returns the hash code for this Float

_@overrides_ class Object

<br/>

`virtual String toString()`<br/>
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
returns true if and only if type_of&lt;Float&gt;(obj) returns true and the float values of both are equal.

_@overrides_ class Object

<br/>

`virtual int compareTo(RFloat num)`<br/>
compares this Float object with the specified Float object for order. The function returns -1, 0, or 1 if this object is less than, equal to, or greater than the specified Float object.

_@overrides_ interface Comparable&lt;Float&gt;

<br/>

`static RFloat valueOf(float val)`<br/>
returns a Float object containing the given float value

<br/>

`static float parse(RString str)`<br/>
returns the float value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

<br/>

`static RFloat valueOf(RString str)`<br/>
returns a Float object containing the float value represented by the given string.

_@throws_ ArgumentException: string parameter is incorrectly formatted.

<br/>

**Protected member functions:**<br/>
`virtual void readObject(io::RObjectInputStream s)`<br/>
reads the Float object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Float&gt;

<br/>

`virtual void writeObject(io::RObjectOutputStream s)`<br/>
writes the Float object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Float&gt;
