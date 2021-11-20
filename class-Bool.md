**class Bool final**<br/>
_aro::Object_ **&lt;-** _aro::Bool_<br/>
Implements interfaces: aro::Cloneable&lt;aro::Bool&gt;, aro::Comparable&lt;aro::Bool&gt;, aro::io::Streamable&lt;aro::Bool&gt;

The class Bool is an object wrapper class for the native 1-bit bool type. The class enables the programmer to use Boolean data where an object data type is required by wrapping the bool value in a Bool object.

**Public data members:**<br/>
`static const RBool IS_TRUE`<br/>
a constant Bool object with the value true

<br/>

`static const RBool IS_FALSE`<br/>
a constant Bool object with the value false

<br/>

**Public member functions:**<br/>
`Bool(bool val)`<br/>
creates a Bool object representing the given bool value. Note it is generally a better choice to use the valueOf(bool) function as it is likely to have a much better time and space performance.

<br/>

`Bool(RString str)`<br/>
creates a Bool object representing the value true if the string argument is not null and is equal, ignoring case, to the string “true”, otherwise represents false.

<br/>

`virtual int hashCode()`<br/>
returns the hash code for this Bool object, i.e. the integer 1231 if this object represents true, or the integer 1237 if this object represents false.

_@overrides_ class Object

<br/>

`virtual bool boolValue()`<br/>
returns the value of the Bool object as a built-in type bool value.

<br/>

`virtual RString toString()`<br/>
returns the string “true” if the Bool object’s value is true otherwise returns the string “false”.

_@overrides_ class Object

<br/>

`virtual bool equals(RObject obj)`<br/>
returns true if and only if type_of&lt;Bool&gt;(obj) returns true and the bool values of both objects are equal.

_@overrides_ class Object

<br/>

`virtual int compareTo(RBool b)`<br/>
compares this Bool object with the specified Bool object. Returns zero if this object represents the same bool value as the argument, 1 if this object represents true and the argument represents false, and -1 value if this object represents false and the argument represents true.

_@overrides_ interface Comparable&lt;Bool&gt;

<br/>

`static int compare(bool x, bool y)`<br/>
compares two built-in type bool values.

<br/>

`static RBool valueOf(RString str)`<br/>
returns a Bool object containing the bool value true if the string value, ignoring case, equals “true”. All other values, including nullref, evaluates to false.

<br/>

`static RBool valueOf(bool val)`<br/>
returns a Bool object containing the given boolean value

<br/>

`static bool parse(RString str)`<br/>
returns the bool value true if the string value, ignoring case, equals “true”. All other values, including nullref, evaluates to false.

<br/>

**Protected member functions:**<br/>
`virtual void readObject(io::RObjectInputStream s)`<br/>
reads the Bool object’s properties from the specified ObjectInputStream.

_@throws_ IOException: error occurred while reading from stream.<br/>
_@overrides_ interface io::Streamable&lt;Bool&gt;

<br/>

`virtual void writeObject(io::RObjectOutputStream s)`<br/>
writes the Bool object’s properties to the specified ObjectOutputStream.

_@throws_ IOException: error occurred while writing to the stream.<br/>
_@overrides_ interface io::Streamable&lt;Bool&gt;
