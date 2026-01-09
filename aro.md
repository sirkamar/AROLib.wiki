# The ARO Core

Namespace `aro` (i.e. the ARO Core) contains classes, interfaces and utilities that are fundamental to the design and operation of the ARO Library. The most important members are class `Object` and interface `Interface` which are the roots of the object and interface hierarchies, respectively.

## Interface Summary

Name | Description
--- | ---
[Comparable&lt;T&gt;](aro-comparable) | This interface imposes a total ordering on the objects of each class that implements it.
[Interface](aro-interface) | The interface Interface is the root of the interface hierarchy.
[Iterable&lt;T&gt;](aro-iterable) | Implementing this interface allows an object to be the target of the "range-based for" iteration or the aro::for_each utility.
[Runnable](aro-runnable) | The Runnable interface should be implemented by any class whose instances are intended to be executed by a thread.

## Class Summary

Name | Description
--- | ---
[Array&lt;T&gt;](aro-array) | The template class Array represents a single dimension array.
[Array2D&lt;T&gt;](aro-array2d) | The template class Array2D represents a 2-dimensional array.
[Bool](aro-bool) | The Bool class wraps a value of the primitive type vbool in an object.
[Char](aro-char) | The Char class wraps a value of the primitive type vchar in an object.
[Double](aro-double) | The Double class wraps a value of the primitive type vdouble in an object.
[Float](aro-float) | The Float class wraps a value of primitive type vfloat in an object.
[Int](aro-int) | The Int class wraps a value of the primitive type vint in an object.
[Long](aro-long) | The Long class wraps a value of the primitive type vlong in an object.
[Math](aro-math) | The class Math contains functions for performing basic numeric operations such as the exponential, logarithm, square root, and trigonometric functions.
[MutableString](aro-mutablestring) | The abstract class MutableString is the base class of the StringBuilder and StringBuffer classes.
[Number](aro-number) | The abstract class Number is the base class of classes Double, Float, Int, Long, and Short.
[Object](aro-object) | Class Object is the root of the object class hierarchy.
[Short](aro-short) | The Short class wraps a value of primitive type vshort in an object.
[String](aro-string) | The String class represents character strings. String objects are immutable.
[StringBuffer](aro-stringbuffer) | A thread-safe, mutable sequence of characters.
[StringBuilder](aro-stringbuilder) | A mutable sequence of characters.
[System](aro-system) | The System class contains several useful data members and member functions.
[Thread](aro-thread) | A Thread class instance represents a thread of execution in a program.

## Exception Summary

Name | Description
--- | ---
[ArgumentException](aro-argumentexception) | Thrown to indicate that a function has been passed an illegal or inappropriate argument.
[Exception](aro-exception) | The class Exception is the base class of all exceptions in the ARO Library. An exception indicates an error condition has occurred that a reasonable application might want to handle.
[CastException](aro-castexception) | Thrown to indicate that an invalid type cast was attempted, or an unexpected class type object was passed to generic function.
[IndexException](aro-indexexception) | Thrown to indicate that an index of some sort (such as to an array, a string, or a vector) is out of range.
[NullException](aro-nullexception) | Thrown when an attempt is made to use a null or uninitialized reference in a case where an object instance is required.
[StateException](aro-stateexception) | Signals that a function has been invoked at a point in time where the state of an object makes the function call invalid, e.g. attempting to delete an element from an empty list.
[ThreadException](aro-threadexception) | Thrown to indicate that a thread has attempted to wait on an object's lock or to notify other threads waiting on an object's lock without owning the specified lock.
[UnsupportedException](aro-unsupportedexception) | Thrown to indicate that the requested function/operation is not supported.

## Utilities Summary

Name | Description
--- | ---
[for_each](Home#collection-iteration) | Applies a custom operation to each element in an array or iterable collection.
[main_function](Home#the-main-function) | Used to designate a global or public static function as the program's main function.
[nullref](Home#the-null-reference) | Global reference constant that is used to reinitialize reference variables.
[Ref&lt;T&gt;](Home#automatic-reference-management) | Used to declare a reference variable to an object class or interface type.
[rnew&lt;T&gt;](Home#automatic-reference-management) | Used to safely instantiate an instance of an object class type and return a reference to that instance.
[sync_lock](Home#multithreading-synchronization) | Applies thread synchronization lock to object instance.
[thisref](Home#the-this-reference) | Evaluates to a reference constant within a class that refers to the class instance itself.
[type_cast&lt;T&gt;](Home#reference-type-checking-and-casting) | Casts (i.e. converts) a reference from one type to a related type.
[type_of&lt;T&gt;](Home#reference-type-checking-and-casting) | Determines if an object instance is an instance of, or is derived from, a specific type.
