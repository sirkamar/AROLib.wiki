**class Number** [abstract]<br/>
_aro::Object_ **&lt;-** _aro::Number_

The class Number is the abstract base class of the numeric wrapper classes such as Double, Float, Int, Long and Short. Derived classes must provide functions to convert the represented numeric value to the built-in types: double, float, int, long and short.

**Public member functions:**<br/>
`virtual short shortValue()`<br/>
returns the number’s value as a short. This may involve rounding or truncation.

<br/>

`virtual int intValue() = 0`<br/>
returns the number’s value as an int. This may involve rounding or truncation. 

<br/>

`virtual long longValue() = 0`<br/>
returns the number’s value as a long. This may involve rounding or truncation.

<br/>

`virtual float floatValue() = 0`<br/>
returns the number’s value as a float. This may involve rounding.

<br/>

`virtual double doubleValue() = 0`<br/>
returns the number’s value as a double. This may involve rounding.
