# The Advanced References & Objects (ARO) Library for C++

**_Application Programming Interface (API) Specification_**

## Jump to Section

- [Introduction](#introduction)
- [Naming Convention](#naming-convention)
- [Namespaces](#namespaces)
- [Data Types](#data-types)
- [Primitives](#primitives)
- [Classes and Interfaces](#classes-and-interfaces)
- [Automatic Reference Management](#automatic-reference-management)
- [Reference Type Redefinition](#reference-type-redefinition)
- [The Null Reference](#the-null-reference)
- [The “this” Reference](#the-this-reference)
- [Array References](#array-references)
- [String References](#string-references)
- [Operators and References](#operators-and-references)
- [Collection Iteration](#collection-iteration)
- [Reference Type Checking and Casting](#reference-type-checking-and-casting)
- [The Weak Reference](#the-weak-reference)
- [The Main Function](#the-main-function)
- [Exception Handling](#exception-handling)
- [Data and Object Streaming](#data-and-object-streaming)
- [Multithreading Synchronization](#multithreading-synchronization)
- [License](#license)

## Introduction

The Advanced References and Objects (ARO) Library for C++ is collection of
classes and supporting utilities that form a class hierarchy having the class
[`aro::Object`](aro-core-Object) as its root (i.e. the base class). The class
[`aro::Object`](aro-core-Object) defines and implements behaviours (i.e. member
functions) that are common to all objects. All classes in the ARO Library
are derived either from the class [`aro::Object`](aro-core-Object) or from other
[`aro::Object`](aro-core-Object)-derived classes. Users of the ARO Library are
similarly required to have their classes derived (i.e. inherit) from class
[`aro::Object`](aro-core-Object) or one of its derived classes in order to
effectively use the library.

## Naming Convention

The ARO Library uses a very easily understood naming convention that makes reading
the code much simpler. All created type names such as classes begin with an uppercase
letter, while the names of all variables, functions and namespaces begin with a
lowercase letter. If the name of a class, function, variable or namespace is composed
of multiple words each of the subsequent words begin with an uppercase letter (e.g.
_CustomClassName_, or _varFunctName_).

Constants defined within the ARO Library are declared using all uppercase letters,
while utility operators/operations use all lowercase letters. If the name of a
constant or utility operator is composed of multiple words, each word is
separated using an underscore (e.g. _CONST_NAME_, or _util_operator_).

## Namespaces

All of the classes and functions in the ARO Library are categorized into groups
(i.e. namespaces) to make them easier to identify and to import. Each namespace
corresponds to a folder on the file system. A namespace folder contains the
header files for all the classes and utilities categorized as belonging to
that namespace. All users of the library are required to add **_"#include
<aro/core.hpp>"_** to their header or source files which will automatically
include all the class files and related utilities belonging to the
[`aro`](aro) namespace (also referred to as the ARO Core).

Header files in the library are typically named for the classes they contain
or the utility they implement. Therefore, for example, one would use the
statement **_"#include <aro/util/date.hpp>"_** to import the class
`aro::util::Date` into a header or source file, or alternatively use the
statement **_"#include <aro/util/all.hpp>"_** to import all the header files
belonging to the `aro::util` namespace.

When a class is being used by other classes and functions that are not members
of the same namespace, the class name must be preceded by its namespace specifier
(e.g. [`aro::Object`](aro-core-Object)), or the C++ **_using_** directive must be
employed. For simplicity, all pages in this wiki will hereinafter assume that the
**_using namespace aro_** directive is applied to all code snippets and examples.

The wiki for the repository provides a detailed description of each of the
library's namespaces and their members.

## Data Types

Data types in the ARO Library fall into one of two categories: value types or reference types. The value types
are so named because their value is copied when assigned to variables or passed as parameters to functions,
i.e. instances are passed by value. Reference types, however, enable directly access the originally created
object, i.e. instances are passed by reference.

## Primitives

The ARO Library defines several value types (also called primitives). These are as follows:

Type Name | Type Description | Byte Size
--------- | ---------------- | ---------
vint | Integer | 4
vchar | Character | 2
vbool | Boolean | 1
vlong | Long integer | 8
vshort | Short integer | 2
vfloat | Floating-point | 16
vdouble | Double-precision floating-point | 32

## Classes and Interfaces

Reference types in the ARO Library are divided along two hierarchies: the class hierarchy and the interface hierarchy,
implemented using the **_class_** and **_interface_** keywords, respectively. Each represents a different tool in the
development process and are both integral to the library’s design.

A class (also called an “object class”) is an implementation of the properties and behaviours (i.e. data members and
member functions) of a certain type of object. An interface, however, is a general specification of behaviours that
a set of object classes must implement. All object classes in the ARO Library have class [`Object`](aro-core-Object) as
their direct or indirect base class, while all interfaces inherit from the interface [`Interface`](aro-core-Interface)
directly or otherwise inherit one or more existing interfaces.

An interface typically includes only “pure virtual” (i.e. abstract) functions, but (although not recommended) may
also include static constant data members.   **_Note: It is against the contract of the ARO Library to include
concrete member functions or non-static non-constant data members in interface declarations._**

The default access type for all member functions and data members declared in an interface is **public**, while the
default access type for class members is **private**. As a general rule, all public and protected member functions
of object classes and interfaces should be declared as virtual functions to enable polymorphic operations.

The general contract of the ARO Library is that all object classes **_must_** inherit (i.e. extend) a single object
class but **_may_** inherit (i.e. implement) as many interfaces as is necessary or none at all.

```cpp
1.  #include <aro/core.hpp>
2.  
3.  using namespace aro;
4.  
5.  interface MyInterface : Interface
6.  {
7.    static const vint CONST_VARIABLE = 25; // static constant data member
8.    
9.    virtual void requiredFunction() = 0; // pure virtual (abstract) function
10. };
11.
```

An interface **_must_** be applied to [`Object`](aro-core-Object)-derived classes. A class that is implementing an interface
should use the syntax illustrated below.

```cpp
1.  #include "MyInterface.h"
2.  
3.  class CustomClass : public Object, public MyInterface
4.  {
5.    public:
6.      CustomClass(); // default constructor
7.      virtual void functionName(); // member function
9.      virtual void requiredFunction(); // from MyInterface
8.    
9.    private:
10.     vint variableName; // data member
11. };
12. 
```

For the purposes of improving readability and to visually distinguish between the class being inherited and
the interface(s) being implemented, the marco keywords `extends` and `implements` have been defined. As such
the above interface and class declarations would appear as follows:

```java
interface MyInterface extends Interface
{
   // details
};
```

and

```java
class CustomClass extends public Object implements public MyInterface
{
   // details
};
```

It should be noted that all interfaces implicitly include virtual access to the public member functions from class
[`Object`](aro-core-Object). As such, those member functions can be invoked directly from references to interface types.

## Automatic Reference Management

All object instances created from ARO Library classes or classes derived from them, are required to be dynamically
instantiated using the C++ `new` operator. As such, the library provides an Automatic Reference Management (ARM)
facility to simplify memory management and monitoring. The ARM facility includes a garbage collector that is
responsible for the automatic deallocation of memory when it determines that no active references to an object
remains within an application. As such users of the ARO Library should **_never_** explicitly use the `delete`
operator on any object instance created from a class defined by or derived from a class in the library.

The ARM facility defines the template `Ref` that is used to
manage raw pointers from the `new` operator.

```cpp
Ref<Object> obj = new Object();
```

The above statement is read: “reference to an Object, obj, is assigned a new instance of class Object”. The template
`Ref` represents a reference (i.e. a smart pointer) and allows access to the referenced object by dereferencing it
using the C++ arrow operator, i.e. `->`. For the purpose of clarity, unless otherwise specified, all instances of
the term “reference” or “references” within this wiki shall hereinafter be interpreted to mean an instance or
instances, respectively, of the template `Ref`.

```cpp
Ref<String> str = obj->toString();
```

To prevent accidental incorrect usage of the raw pointer returned by the `new` operator, the ARO Library provides
a wrapper template `rnew` to safely instantiate and return a reference to an instance of a given class. Constructor
parameters, if any, should be specified within the parentheses as usual.

```cpp
// never do this, as it will cause a memory leak
new String("Text")->toUpperCase();

// Either do it like this
Ref<String> str = new String("Text");
str->toUpperCase();

// or use rnew to create a reference
rnew<String>("Text")->toUpperCase();
```

The ARM facility is included as a part of the ARO Core.

## Reference Type Redefinition

The ARO Library has adopted a simplified convention for handling reference types by using the C++ **typedef** or
**using** directive. For Example, given a class `CustomClass` the following convention is used:

```cpp
1.  #include "MyInterface.h"
2.  
3.  class CustomClass; // forward declaration
4.  typedef Ref<CustomClass> RCustomClass; // reference type
5.  
6.  class CustomClass extends public Object implements public MyInterface
7.  {
8.    public:
9.      CustomClass(); // default constructor
10.     CustomClass(RCustomClass rcc); // copy constructor
11.     // other constructors, member functions, and data members
12. };
13.
```

As a result, declaring a reference to an instance of `CustomClass` may be simplified to:

```cpp
RCustomClass rcc = new CustomClass();
```

The reference types for all object classes and interfaces defined within the library have been similarly redefined
to conform to this convention, e.g. class [`Object`](aro-core-Object) references are declared as follows:

```cpp
RObject obj = new Object();
```

It is recommended that clients and users of the library also adopt this convention of reference type redefinition
for use with their own object classes and interfaces.

## The Null Reference

For the purpose of initialization, the ARO Library has declared and defined a single constant reference, `nullref`,
called the null reference. It is type convertible to all reference types and may be passed as a parameter to a function
or used to clear a reference from pointing to an object. By default, all uninitialized references are equivalent to the
null reference unless and until an object is assigned it. Any attempt to initialize a reference with a null pointer,
or to dereference an uninitialized reference (or a reference that has been assigned the null reference) will cause
a [`NullException`](aro-NullException) to be thrown.

```cpp
RObject obj = new Object(); // declare and initialize obj

obj = nullref; // clear obj from pointing to the Object instance

if(obj == nullref)
    System::out->println("obj is null");
```

As the throwing of a [`NullException`](aro-NullException) is typically a runtime error caused by a flaw in program
design rather than as a normal expected possible error condition, it is only listed in the **_@Throws_** section of
function specifications in the repository's wiki, where it may be explicitly thrown by the function.

Performance wise, it is helpful to clear references that are no longer needed by assigning them the null reference. This
enables the ARM facility to more quickly identify objects that are no longer actively referenced and are therefore eligible
for automatic memory deallocation.

## The “this” Reference

The C++ “this” pointer is an implicit raw pointer to an instance of a class. To avoid situations where the pointer
could be improperly used, the library defines a macro constant `thisref` that evaluates to a reference to the object
pointed to by the “this” pointer. It may be used in all contexts where the “this” pointer may be legally used. It is
recommended that users of the ARO Library always use `thisref` instead of the “this” pointer. For example:

```cpp
System::out->println(thisref->toString());
```

## Array References

The ARO Library has defined the [`Object`](aro-core-Object)-derived template class [`Array`](aro-core-Array), which represents
a single dimension array. An [`Array`](aro-core-Array) class instance may be of any value type (e.g. `vint`, `vfloat`, etc.)
or reference type (e.g. [`Object`](aro-core-Object), [`String`](aro-core-String), etc.), or even an array of array references.
The ARO Library has, however, also defined the template class [`Array2D`](aro-core-Array2D) to embody 2 Dimensional arrays
(i.e. array of arrays). Note that, as is the case for value types, the type parameter for [`Array`](aro-core-Array) and
[`Array2D`](aro-core-Array2D) instances should be the class or interface name, not the reference type name.
For example:

```cpp
Ref<Array<Object>> objArr = new Array<Object>(5); // never use “Array<RObject>”
```

Similar to that done for other classes, `Ref<Array>` and `Ref<Array2D>` have also been type redefined as `RArray` and
`RArray2D`, respectively. The following examples demonstrate how to declare references to arrays:

 ```cpp
// constructs a newly allocated instance of a 5-element array of integers
RArray<vint> intArr = new Array<vint>(5); 

// creates and initializes a 4-element array of characters
RArray<vchar> charArr = {'A', 'B', 'C', 'D'};

// constructs a newly allocated instance of a 10-element array of Object references (i.e. Refs, not actual objects)
RArray<Object> objArr = new Array<Object>(10);

// constructs a newly allocated instance of a 3-row by 2-column (2 dimensional) array of long integers
RArray2D<vlong> lngArr = new Array2D<vlong>(3, 2);

// creates and initializes a mixed-length 2-dimensional array of Strings
RArray2D<String> strArr = { {"1", "2", "3", "4"}, {"6", "7"}, {"8", "9", "10"} };
```

## String References

For simplicity, the ARO Library has been customized to seamlessly interact with C++ native string literals by treating
them, as much as is possible, as instances of class [`String`](aro-core-String). As a result, a native string literal can be
used in any situation where a reference to a [`String`](aro-core-String) object is required, such as being used as a function
parameter. String literals, however, cannot be directly dereferenced and must first be assigned to a regular string
reference variable in order to access any class [`String`](aro-core-String) member functions.

```cpp
// initialize explicitly via call to constructor
RString str = new String("a string text");

// initialize implicitly via direct assignment
RString str2 = "another string";
```

It should be noted that, performance wise, it is more efficient to initialize [`String`](aro-core-String) references via
direct assignment than via an explicit call to the constructor.

## Operators and References

For the purpose of convenience, the ARO Library has defined several operator functions that are designed to work in
collaboration with references in general or with references to specific types. The following operator functions have
been defined.

Operator/Operation | Description | Applies to Reference Types
------------------ | ----------- | --------------------------
= | Assignment | All
-> | Member Access | All
== | Equality | All
!= | Inequality | All
\+ | Concatenation | String
+= | Concatenate and Assign | String
[ ] | Subscript | Array
for(:) | Collection Iteration | Array and Iterable
for_each | Customised Collection Iteration | Array and Iterable
type_cast | Type Casting | All
type_of | Type Checking | All
sync_lock | Multi-threading Synchronization | All

Note:  
The equality and inequality operators do not actually compare the objects being pointed to by the references but
rather the system memory address (i.e. pointer value) of the objects being referenced. As such the operators are
used to determine whether or not two references are pointing to the same exact object. This is also the default
implementation of the [`Object::equals(RObject)`](aro-core-Object#virtual-bool-equalsrobject-obj) member function.
Derived classes should, typically, override the `equals` member function to provide a value-based equality comparison.

## Collection Iteration

For ease of use, the ARO Library has included support for the “range-based for” iteration operation to allow for
simplified traversal over the elements of an [`Array`](aro-core-Array) instance, or an iterable collection (i.e. any
class that implements the [`Iterable`](aro-Iterable) interface), such as `ArrayList`, `LinkedList`, `Vector` or
several other collection implementations within the ARO Utilities namespace. Please note: the “range-based for”
iteration provides a _read-only_ view of an [`Array`](aro-core-Array) or an iterable collection.

```cpp
RArray<vint> intArr = {1, 2, 3, 4, 5};
for(vint n : intArr)
   System::out->print(n);

util::RVector<String> strVec = new util::Vector<String>(2);
strVec->add("A String");
strVec->add("Another");
for(RString str : strVec)
   System::out->println(str);
```

Additionally, the `for_each` operation allows for the execution of a specified function for each element in
an array or iterable collection.

```cpp
void printInt(vint num)
{
   System::out->println(num);
}

for_each(intArr, printInt); // calls the printInt function for each item in the intArr array


void printObject(RObject obj)
{
   System::out->println(obj->getType() + "[" + obj + "]");
}

for_each(strVec, printObject); // calls the printObject function for each element in the strVec collection


// you may also use lambda functions inline with for_each
vint total = 0;

for_each(intArr, [&total](vint num){
   System::out->println("Total: " + String::valueOf(total) + ", Num: " + String::valueOf(num));
   total = total + num;
});

System::out->println("Final Total: " + String::valueOf(total));

```

## Reference Type Checking and Casting

A reference variable may be directly assigned to another reference variable of the same type or a base type. However,
a base type reference cannot be directly assigned to a reference of a derived type, nor can unrelated reference types
be directly assigned to each other.

The ARO Library has provided the `type_cast` operator for explicitly converting between reference types. Reference type
casting is performed along hierarchies. Attempting to cast a reference to an unrelated type causes a
[`CastException`](aro-CastException) to be thrown. As such the `type_of` operator is provided to check if a referenced
object is of a specific type (or one of its derived types). The target class or type name be specified in angle brackets.

```cpp
RString str = "a string text"; // create a String object

RObject obj = str; // direct assignment to base class reference

if(type_of<String>(obj))
   str = type_cast<String>(obj); // cast to derived class reference
```

## The Weak Reference

The template class [`Weak`](aro-Weak) is provided by the ARO Core as a wrapper object that maintains a weak reference
to an instance of a class. The reference is considered as “weak” because it is not monitored by the _ARM facility_.
Therefore, the existence of a weak reference to an object will not prevent the automatic deletion of memory allocated
to that object. This is useful especially as it relates to preventing the circular reference problem (where two or
more objects each hold active references to the other and therefore prevents any of them from being finalized and
deleted, even where none of them is ever otherwise actively referenced again within the program). In such instances
it is more appropriate to use weak references.

```cpp
RObject obj = new Object(); // create active reference

RWeak<Object> wobj = new Weak<Object>(obj); // may use constructor
\\ RWeak<Object> wobj = obj; // or may use direct reference assignment

obj = nullref; // clear the active reference

if((obj = wobj->get()) != nullref) // get() returns an active reference if not deleted
   System::out->println(obj->toString());
```

## The Main Function

The entry point to any program built using the ARO Library is the main function. The name of the main function
can be any valid identifier, but it must have the following signature:

```cpp
void functName(RArray<String> args)
```

The “args” parameter is an array of strings containing all of the arguments, if any, specified on the command line
when the program is executed. To designate a function as the program’s main function, use the following syntax:

```cpp
main_function = functName; // to designate a global function, or

main_function = ClassName::functName; // to designate a static class member function
```

_Please note:_ it is a link-time error to specify a standard C++ `main` function within your application.

## Exception Handling

To handle exceptions that may be thrown within a function, users of the ARO Library should wrap statements,
including function calls, that may throw exceptions within an exception handling block (as demonstrated below).
This enables the programmer to handle exceptions that may be thrown so as to be able to identify the exception type,
retrieve the exception message, and respond appropriately.

```cpp
1.  #include <aro/core.hpp>
2.  
3.  using namespace aro;
4.  
5.  void sysMain(RArray<String> args)
6.  {
8.     ex_try
9.     {
10.       // execute the body of your code here
11.       if(args->length == 0)
12.         ex_throw new StateException("Args required");
13.    }
14.    ex_catch
15.    {
16.       ex_handle(StateException)
17.       {
18.          ex_var->printException();
19.       }
20.       ex_handle(Exception)
21.       {
22.          System::err->println(ex_var->getMessage());
23.       }
24.       ex_finally
25.       {
26.          System::err->println("Always executed");
27.       }
28.    }
29.    ex_end 
30. }
31. 
32. main_function = sysMain;
33.
```

The `ex_try` keyword marks the beginning of an exception monitoring block.

The `ex_throw` operator causes a reference to an exception object to be thrown. An unhandled exception will cause the program
(or the currently executing thread) to immediately enter finalization and then terminate.

The `ex_catch` keyword marks the end of the exception monitoring block and the beginning of the exception handling block.

An `ex_catch` block does not automatically handle exceptions. An `ex_handle` block must be specified inside of
the `ex_catch` block in order to handle a specific exception type (or one of its derived types) otherwise the
exception will remain unhandled and will be passed out into to the next enclosing function block. The `ex_handle`
operator takes as its parameter the exception class type name. It also implicitly declares a reference
variable `ex_var` of the exception class type specified.

The `ex_finally` block doesn't handle exceptions. It is merely a mechanism to allow for the carrying out of activities
that must occur whether or not an exception occurs, or whether or not it was handled. If an exception wasn't handled
prior to the `ex_finally` block it will be passed along after the `ex_finally` block has executed. The `ex_finally`
block must be the last or the only block within the `ex_catch` block.

An `ex_rethrow` statement causes an exception being handled to be passed along. The `ex_rethrow` may only be used
in an `ex_handle` block; it has no effect in the `ex_finally` block.

The `ex_end` keyword marks the end of the exception handling block and must always be specified.

## Data and Object Streaming

The ARO Library provides support for data and object streaming via its Streaming API available in the
Input/Output namespace (i.e. `aro::io`). The library provides built-in support for streaming of the primitive
types `vint`, `vbool`, `vchar`, `vlong`, `vshort`, `vfloat` and `vdouble`. It also offers streaming capabilities
for class objects via the [`Streamable<T>`](aro-io-Streamable) template interface. By implementing the
[`Streamable<T>`](aro-io-Streamable) interface a class enables its instances to be written to an
[`ObjectOutputStream`](aro-io-ObjectOutputStream) and read from an [`ObjectInputStream`](aro-io-ObjectInputStream).
The ARO Core classes [`Array`](aro-core-Array), [`Array2D`](aro-core-Array2D), [`String`](aro-core-String), and the
wrapper classes [`Int`](aro-core-Int), [`Bool`](aro-core-Bool), [`Char`](aro-core-Char), [`Long`](aro-core-Long),
[`Float`](aro-core-Float), [`Short`](aro-core-Short) and [`Double`](aro-core-Double) all implement the
[`Streamable<T>`](aro-io-Streamable) interface.

Note: An attempt to transmit an object instance for a class that does not implement the [`Streamable<T>`](aro-io-Streamable)
interface will result in an [`IOException`](aro-io-IOException) being thrown indicating that the class of object is not
streamable.

```cpp
1. #include <aro/core.hpp>
2. #include <aro/io/all.hpp>
3. 
4. using namespace aro;
5. 
6. class StreamObject extends public Object implements public io::Streamable<StreamObject>
7. {
8.    public:
9.       StreamObject(vint id=0, RString str="", vfloat bal=0.0f)
10.       {
11.          idNo=id;
12.          name=str;
13.          balance=bal;
14.       }
15. 
16.       //setters and getters
17. 
18.       virtual RString toString()
19.       {
20.          return "ID#:" + String::valueOf(idNo) +
21.                 ", Name:" + name + ", Balance:" + String::valueOf(balance);
22.       }
23. 
24.    protected:
25.       virtual void writeObject([RObjectOutputStream](aro-io-ObjectOutputStream) os)
26.       {
27.          os->writeInt(idNo);
28.          os->writeObject(name);
29.          os->writeFloat(balance);
30.       }
31. 
32.       virtual void readObject([RObjectInputStream](aro-io-ObjectInputStream) is)
33.       {
34.          idNo = is->readInt();
35.          name = type_cast<String>(is->readObject());
36.          balance = is->readFloat();
37.       }
38. 
39.    private:
40.       vint idNo;
41.       RString name;
42.       vfloat balance;
43. };
44. 
45. void appStart(RArray<String> args)
46. {
47.    ex_try
48.    {
49.       Ref<StreamObject> rso = new StreamObject(11, "John Doe", 125.7f);
50.       System::out->println(rso); // calls the toString() member function
51. 
52.       io::RFileOutputStream fos = new io::FileOutputStream("filename.dat");
53.       io::RObjectOutputStream outs = new io::ObjectOutputStream(fos);
54.    
55.       outs->writeObject(rso);
56.       outs->close(); // also closes the FileOutputStream
57. 
58.       io::RFileInputStream fis = new io::FileInputStream("filename.dat");
59.       io::RObjectInputStream ins = new io::ObjectInputStream(fis);
60. 
61.       RObject obj = ins->readObject();
62.       ins->close(); // also closes FileInputStream
63. 
64.       System::out->println(obj); // calls obj->toString()
65. 
66.       Ref<StreamObject> rso2 = type_cast<StreamObject>(obj);
67.       System::out->println(rso2);
68.    }
69.    ex_catch
70.    {
71.       ex_handle(io::IOException)
72.       {
73.          ex_var->printException();
74.       }
75.    }
76.    ex_end
77. }
78. 
79. main_function = appStart;
80. 
```

All classes that implement the `Streamable` interface are required to define the `writeObject` and `readObject`
member functions. It is recommended that these be made **protected** or **private**. Additionally, all `Streamable`
classes must provide a no-argument constructor. If a class doesn’t wish for a no-argument constructor to be made
available to clients, then it may declare it as protected or private, but it must then, of necessity, declare
`io::Streamable<T>` as a friend, where `T` is the class name.

To provide object streaming version control, `Streamable` classes may provide a _`getStreamVersionID()`_ member
function that returns a _streamVersionID_ value as a `vlong`. If a _`getStreamVersionID`_ member function is not provided
the Streaming API will use a default streamVersionID value. When deserializing (i.e. reading) an object from a stream,
if the class’ _streamVersionID_ value is different from the one in the stream, an `IOException` is thrown indicating
a `Streamable` class stream version mismatch.

The `Streamable` interface is a template (i.e. generic) and, when implemented by a class, it operates as a tag that
registers that class type with the Streaming API. As such a class that implements the interface does not automatically
pass on its streaming capabilities to derived classes. A derived class that wants to be streamable must also implement
the `Streamable` interface for its class type and override both the `readObject` and `writeObject` member functions.
The overridden member functions should either call its base class’ `readObject` and `writeObject` member functions as
either the first line of code in both or the last line of code in both. Mixing the order of writing data to and reading
data from a stream is a logic error and will most likely lead to data corruption and/or undefined behaviour.

```cpp
1.  #include "StreamObject.h"
2.  
3.  class StreamDerived extends public StreamObject implements public io::Streamable<StreamDerived>
4.  {
5.    public:
6.       StreamDerived(vint id=0, RString str="", vfloat bal=0.0f, RString type, vlong version)
7.          :StreamObject(id, str, bal)
8.       {
9.          systemType = type;
10.         installedVersion = version;
11.      }
12.       
13.      // setters and getters
14.       
15.      virtual RString toString()
16.      {
17.         return StreamObject::toString() + ", System Type: " + systemType
18.            + ", Installed Version: " + String::valueOf(installedVersion);
19.      }
20.    
21.   protected:
22.      virtual void writeObject([RObjectOutputStream](aro-io-ObjectOutputStream) os)
23.      {
24.         StreamObject::writeObject(os); // call to base class
25.         os->writeObject(systemType);
26.         os->writeLong(installedVersion);
27.      }
28. 
29.      virtual void readObject([RObjectInputStream](aro-io-ObjectInputStream) is)
30.      {
31.         StreamObject::readObject(is); // call to base class
32.         systemType = type_cast<String>(is->readObject());
33.         installedVersion = is->readLong();
34.      }
35.    
36.   private:
37.      RString systemType;
38.      vlong installedVersion;
39. };
40. 
```

## Multithreading Synchronization

The ARO Library provides support for multithreading synchronization via the `sync_lock` operator. The operator
enables a reference to be locked for exclusive access by the current thread. Other threads attempting to lock
the same reference will be blocked until the reference is unlocked. The reference is automatically unlocked
when the current thread exits the scope in which the `sync_lock` operator was applied.

```cpp
1.  #include <aro/core.hpp>
2.
3.  using namespace aro;
4.
5.  class SyncCounter;
6.  typedef Ref<SyncCounter> RSyncCounter;
7.
8.  class SyncCounter extends public Object
9.  {
10.    public:
11.       virtual void increment()
12       {
13.         sync_lock(thisref)
14.         {
15.            count++;
16.         }
17.      }
18.
19.      virtual vint getCount()
20.      {
21.         sync_lock(thisref)
22.         {
23.            return count;
24.         }
25.      }
26.
27.   private:
28.      vint count = 0;
29. };
30.
31. class Runner extends public Thread
32. {
33.    public:
34.       Runner(RSyncCounter count) : counter(count) {}
35.       
36.       virtual void run()
37.       {
38.          for(vint i = 0; i < 1000; i++)
39.          {
40.             counter->increment();
41.
42.             Thread::sleep(((vint)(Math::random()*20))+5);
43.          }
44.       }
45.
46.    private:
47.         RSyncCounter counter;
48. };
49. 
50. void app_main(RArray<String> args)
51. {
52.   RSyncCounter counter = new SyncCounter();
53.
54.   RThread thread1 = new Runner(counter);
55.   RThread thread2 = new Runner(counter);
56.
57.   thread1->start();
58.   thread2->start();
59.   
60.   thread1.join();
61.   thread2.join();
62.
63.   System::out->println("Final count: " + String::valueOf(counter->getCount()));
64. }
65.
66. main_function = app_main;
67.
```

In the example above, the `sync_lock` guarantees that the final count will be 2000.
Without the `sync_lock`, the value of the final count cannot be guaranteed.

The `sync_lock` operator may be used with any non-null reference of any type. It is
recommended that the operator be used whenever shared objects are being accessed or
modified by multiple concurrent threads.

## License

Licensed as Open Source under the [MIT License](https://opensource.org/license/mit).

Copyright (c) 2007-2026, Sirrom Technologies Limited. All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
