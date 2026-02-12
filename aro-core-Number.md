# class Number

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Number_

using RNumber = Ref&lt;Number&gt;

## <!-- horizontal separator -->

class **`Number`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-core-Object)**  

The class `Number` is the abstract base class of the numeric wrapper
classes such as `Double`, `Float`, `Int`, `Long` and `Short`. Derived
classes must provide functions to convert the represented numeric
value to the primitive types `vdouble`, `vfloat`, `vint`, `vlong`
and `vshort`.

## Public Member Functions

### **virtual vshort shortValue()**

returns the number’s value as a `vshort`. This may involve rounding
or truncation.

### **virtual vint intValue() = 0**

returns the number’s value as an `vint`. This may involve rounding
or truncation.

### **virtual vlong longValue() = 0**

returns the number’s value as a `vlong`. This may involve rounding
or truncation.

### **virtual vfloat floatValue() = 0**

returns the number’s value as a `vfloat`. This may involve rounding.

### **virtual vdouble doubleValue() = 0**

returns the number’s value as a `vdouble`. This may involve rounding.
