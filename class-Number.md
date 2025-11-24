# class Number [abstract]

_aro::Object_ **&lt;-** _aro::Number_

The class Number is the abstract base class of the numeric wrapper classes such as Double, Float, Int, Long and Short. Derived classes must provide functions to convert the represented numeric value to the primitive types vdouble, vfloat, vint, vlong and vshort.

## Public member functions

### `virtual vshort shortValue()`

returns the number’s value as a short. This may involve rounding or truncation.

### `virtual vint intValue() = 0`

returns the number’s value as an int. This may involve rounding or truncation.

### `virtual vlong longValue() = 0`

returns the number’s value as a long. This may involve rounding or truncation.

### `virtual vfloat floatValue() = 0`

returns the number’s value as a float. This may involve rounding.

### `virtual vdouble doubleValue() = 0`

returns the number’s value as a double. This may involve rounding.
