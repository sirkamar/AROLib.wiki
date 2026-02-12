# class Math

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Math_

## <!-- horizontal separator -->

class **`Math`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-core-Object)**  

The class `Math` contains public static data members and member functions for performing basic arithmetic operations such as the elementary exponential, logarithm, square root, and trigonometric functions. It cannot be instantiated.

## Public Data Members

### **static const vdouble E**

The `vdouble` value that is closer than any other to e, the base of the natural logarithms.

### **static const vdouble PI**

The `vdouble` value that is closer than any other to pi, the ratio of the circumference of a circle to its diameter.

## Public Member Functions

### **static vint maximum(vint x, vint y)**

Returns the largest of two integers x and y

### **static vint minimum(vint m, vint y)**

Returns the smallest of two integers x and y

### **static vdouble sine(vdouble x)**

Returns the trigonometric sine of a number

### **static vdouble sqrt(vdouble x)**

Returns the square root of a number

### **static vdouble round(vdouble x)**

Rounds a number to its nearest whole number

### **static vint factorial(vint x)**

Returns the factorial of a given integer

### **static vdouble random()**

Returns a random double in the range 0.0 to 0.9

### **static vdouble natLog(vdouble x)**

Returns the natural log of a number

### **static vdouble toCeil(vdouble x)**

Returns the next highest whole number

### **static vdouble cosine(vdouble x)**

Returns the trigonometric cosine of x

### **static vdouble tangent(vdouble x)**

Returns the trigonometric tangent of x

### **static vfloat toFloor(vfloat x)**

Returns the next lowest whole number

### **static vfloat absolute(vfloat x)**

Returns the absolute value of x, i.e. |x|

### **static vdouble exponent(vdouble x)**

Returns the value of e to the power of x

### **static vdouble log10(vdouble x)**

Returns the log base 10 of a number

### **static vdouble maximum(vdouble x, vdouble y)**

Returns the largest of two doubles

### **static vdouble minimum(vdouble x, vdouble y)**

Returns the smallest of two doubles

### **static vdouble toDegrees(vdouble x)**

Converts a radian value to degrees

### **static vdouble toRadians(vdouble x)**

Converts a value in degrees to radians

### **static vdouble power(vdouble x, vdouble y)**

Returns the value of x to the power of y

### **static vdouble round(vdouble x, vint precision)**

Rounds a number to the specified decimal precision
