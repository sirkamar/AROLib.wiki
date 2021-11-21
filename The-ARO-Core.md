The ARO Core (i.e. namespace aro) contains classes, interfaces and utilities that are fundamental to the design and operation of the ARO Library. The most important members are class `Object` and interface `Interface` which are the roots of the object and interface hierarchies, respectively.

### Interface Summary
Name | Description
--- | ---
[Comparable&lt;T&gt;](interface-comparable) |	This interface imposes a total ordering on the objects of each class that implements it.
[Interface](interface-interface) | The interface Interface is the root of the interface hierarchy.
[Iterable&lt;T&gt;](interface-iterable) | Implementing this interface allows an object to be the target of the “range-based for” iteration or the aro::for_each utility.
[Runnable](interface-runnable) | The Runnable interface should be implemented by any class whose instances are intended to be executed by a thread.

### Class Summary
Name | Description
--- | ---
[Array&lt;T&gt;](class-array) | The template class Array represents a single dimension array.
[Array2D&lt;T&gt;](class-array2d) | The template class Array2D represents a 2-dimensional array.
[Bool](class-bool) | The Bool class wraps a value of the built-in type bool in an object.
[Char](class-char) | The Char class wraps a value of the built-in type char in an object.
[Double](class-double) | The Double class wraps a value of the built-in type double in an object.
[Float](class-float) | The Float class wraps a value of built-in type float in an object.
[Int](class-int) | The Int class wraps a value of the built-in type int in an object.
[Long](class-long) | The Long class wraps a value of the built-in type long in an object.
[Math](class-math) | The class Math contains functions for performing basic numeric operations such as the exponential, logarithm, square root, and trigonometric functions.
[MutableString](class-mutablestring) | The abstract class MutableString is the base class of the StringBuilder and StringBuffer classes.
[Number](class-number) | The abstract class Number is the base class of classes Double, Float, Int, Long, and Short.
[Object](class-object) | Class Object is the root of the object class hierarchy.
[Short](class-short) | The Short class wraps a value of built-in type short in an object.
[String](class-string) | The String class represents character strings. String objects are immutable.
[StringBuffer](class-stringbuffer) | A thread-safe, mutable sequence of characters.
[StringBuilder](class-stringbuilder) | A mutable sequence of characters.
[System](class-system) | The System class contains several useful data members and member functions.
[Thread](class-thread) | A Thread class instance represents a thread of execution in a program.

### Exception Summary
Name | Description
--- | ---
[ArgumentException](class-argumentexception) | Thrown to indicate that a function has been passed an illegal or inappropriate argument.
[Exception](class-exception) | The class Exception is the base class of all exceptions in the ARO Library. An exception indicates an error condition has occurred that a reasonable application might want to handle.
[CastException](class-castexception) | Thrown to indicate that an invalid type cast was attempted, or an unexpected class type object was passed to generic function.
[IndexException](class-indexexception) | Thrown to indicate that an index of some sort (such as to an array, a string, or a vector) is out of range.
[NullException](class-nullexception) | Thrown when an attempt is made to use a null or uninitialized reference in a case where an object instance is required.
[StateException](class-stateexception) | Signals that a function has been invoked at a point in time where the state of an object makes the function call invalid, e.g. attempting to delete an element from an empty list.
[ThreadException](class-threadexception) | Thrown to indicate that a thread has attempted to wait on an object's lock or to notify other threads waiting on an object's lock without owning the specified lock.
[UnsupportedException](class-unsupportedexception) | Thrown to indicate that the requested operation/function is not supported.
