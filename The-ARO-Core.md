The ARO Core (i.e. namespace aro) contains classes, interfaces and utilities that are fundamental to the design and operation of the ARO Library. The most important members are class `Object` and interface `Interface` which are the roots of the object and interface hierarchies, respectively.

### Interface Summary
Name | Description
--- | ---
Comparable<T> |	This interface imposes a total ordering on the objects of each class that implements it.
Interface | The interface Interface is the root of the interface hierarchy.
Iterable<T> | Implementing this interface allows an object to be the target of the “range-based for” iteration or the aro::for_each utility.
Runnable | The Runnable interface should be implemented by any class whose instances are intended to be executed by a thread.

### Class Summary
Name | Description
--- | ---
Array<T> | The template class Array represents a single dimension array.
Array2D<T> | The template class Array2D represents a 2-dimensional array.
Bool | The Bool class wraps a value of the built-in type bool in an object.
Char | The Char class wraps a value of the built-in type char in an object.
Double | The Double class wraps a value of the built-in type double in an object.
Float | The Float class wraps a value of built-in type float in an object.
Int | The Int class wraps a value of the built-in type int in an object.
Long | The Long class wraps a value of the built-in type long in an object.
Math | The class Math contains functions for performing basic numeric operations such as the exponential, logarithm, square root, and trigonometric functions.
Number | The abstract class Number is the base class of classes Double, Float, Int, Long, and Short.
Object | Class Object is the root of the object class hierarchy.
Short | The Short class wraps a value of built-in type short in an object.
String | The String class represents character strings. String objects are immutable.
StringBuffer | A thread-safe, mutable sequence of characters.
StringBuilder | A mutable sequence of characters.
System | The System class contains several useful data members and member functions.
Thread | A Thread is a thread of execution in a program.

### Exception Summary
Name | Description
--- | ---
ArgumentException | Thrown to indicate that a function has been passed an illegal or inappropriate argument.
Exception | The class Exception is the base class of all exceptions in the ARO Library. An exception indicates an error condition has occurred that a reasonable application might want to handle.
IndexException | Thrown to indicate that an index of some sort (such as to an array, a string, or a vector) is out of range.
NullException | Thrown when an attempt is made to use a null or uninitialized reference in a case where an object instance is required.
StateException | Signals that a function has been invoked at a point in time where the state of an object makes the function call invalid, e.g. attempting to delete an element from an empty list.
ThreadException | Thrown to indicate that a thread has attempted to wait on an object's lock or to notify other threads waiting on an object's lock without owning the specified lock.
UnsupportedException | Thrown to indicate that the requested operation/function is not supported.
