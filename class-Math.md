**class Math final**<br/>
_aro::Object_ **&lt;** _aro::Math_

The class Math contains data members and member functions for performing basic numeric operations such as the elementary exponential, logarithm, square root, and trigonometric functions. It cannot be instantiated.

**Public data members:**<br/>
`static const double E`<br/>
The double value that is closer than any other to e, the base of the natural logarithms.

<br/>

`static const double PI`<br/>
The double value that is closer than any other to pi, the ratio of the circumference of a circle to its diameter.

<br/>

**Public member functions:**<br/>
`static int maximum(int x, int y)`<br/>
Returns the largest of two integers x and y

<br/>

`static int minimum(int m, int y)`<br/>
Returns the smallest of two integers x and y

<br/>

`static float sine(float x)`<br/>
Returns the trigonometric sine of a number

<br/>
static float sqRt(float x)
Returns the square root of a number

static float round(float x)
Rounds a number to its nearest whole number

static int factorial(int x)
Returns the factorial of a given integer

static float random()
Returns a random float in the range 0.0 to 0.9

static float natLog(float x)
Returns the natural log of a number

static float toCeil(float x)
Returns the next highest whole number

static float cosine(float x)
Returns the trigonometric cosine of x

static float tangent(float x)
Returns the trigonometric tangent of x

static float toFloor(float x)
Returns the next lowest whole number

static float absolute(float x)
Returns the absolute value of x, i.e. |x|

static float exponent(float x)
Returns the value of e to the power of x

static float logBase10(float x)
Returns the log base 10 of a number

static float maximum(float x, float y)
Returns the largest of two floats

static float minimum(float x, float y)
Returns the smallest of two floats

static float toDegrees(float x)
Converts a radian value to degrees

static float toRadians(float x)
Converts a value in degrees to radians

static float power(float x, float y)
Returns the value of x to the power of y
