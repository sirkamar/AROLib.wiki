# ARO Core Utilities

namespace [aro](aro)

##

The aro namespace (ARO Core) provides several global utilities for use with
the various reference (i.e. classes and interfaces) types defined within or
from the ARO Library.

## Reference Creation

### `Ref<T>`

The template `Ref<T>` represents a managed reference to an instance of an
object class. The reference is considered as managed because its value is
monitored by the Automatic Reference Management (ARM) facility, which
will automatically delete it when it determines it is no longer in use.

```cpp
void functionName()
{
    Ref<Object> obj = new Object();

    System::out->println(obj);
}
```

### `rnew<T>(args...)`

The `rnew` function constructs a newly allocated instance of instance of the specified type `T` and
returns an initialized `Ref` of the same type. Constructor parameters
for the class of `T`, if any, may be passed in as arguments `args...`.

```cpp
void functionName()
{
    Ref<String> str = rnew<String>("A text string");

    System::out->println(str);
}
```

## Reference Type Management

### `type_of<T>(item)`

The function `type_of` evaluates the specified referenced item and
returns `true` if it is of the specified type `T` or is a subtype
of `T`, otherwise returns `false`.

### `type_cast<T>(item)`

The function `type_cast` attempts to convert the provided reference
to a reference of the specified type `T`. If the referenced object
instance is of or derived from `T`, then a reference of type `T` is
returned, otherwise a [CastException](aro-CastException) is thrown.

```cpp
void funtionName()
{
    Ref<Object> obj = "A text string";

    if(type_of<String>(obj))
    {
        Ref<String> str = type_cast<String>(obj);

        System::out->println(str);
    }

}
```

## Reference Constants

### `nullref`

For the purpose of initialization, the ARO Library has defined and
declared a single constant reference, `nullref`, called the null
reference. It is type convertible to all reference types and may be
passed as a parameter to a function or used to clear a reference
from pointing to an object. By default, all uninitialized references
are equivalent to the null reference unless and until an object is
assigned it. Any attempt to dereference an uninitialized reference
or a reference that has been assigned the null reference will cause
a [`NullException`](aro-NullException) to be thrown.

Performance wise, it is helpful to clear references that are no longer
needed by assigning them the null reference. This enables the ARM facility
to more quickly identify objects that are no longer actively referenced and
are therefore eligible for automatic finalization and memory deallocation.

```cpp
void functionName()
{
    Ref<Object> obj1 = new Object();
    Ref<Object> obj2 = obj1;
    obj1 = nullref;
    Ref<Object> obj3;
    
    System::out->println("Obj1:" + obj1 + ", obj2:" + obj2 + ", obj3:" + obj3);
}
```

### `thisref`

To avoid situations where the C++ “this” pointer (an implicit raw pointer to
an instance of a class) could be improperly used, the ARO Library defines a
macro constant `thisref` that evaluates to a reference to the object pointed
to by the “this” pointer. It may be used in all contexts where the “this”
pointer may be legally used. It is recommended that users of the ARO Library
always use `thisref` instead of the “this” pointer.

## Collection Iteration

### `for(Ref<T> item : collection)`

The range-based for loop is supported by the ARO Library for references to
to instances of all [Array](aro-core-Array) (and [Array2D](aro-core-Array2D)) types,
as well as classes that implement the [Iterable](aro-Iterable) interface.
It allows for the sequential traversal of items in the specified collection,
retrieving one item at a time for each iteration of the for loop.

```cpp
void funtionName()
{
    Ref<Array<String>> strArr = {"This","is","good"};

    for(Ref<String> str : strArr)
    {
        System::out->println(str);
    }
}
```

### `for_each(collection, function)`

As with the range-based for loop, the `for_each` function supports the use of
instances of all [Array](aro-core-Array) (and [Array2D](aro-core-Array2D)) types, as
well as classes that implement the [Iterable](aro-Iterable) interface. It
allows for the sequential traversal of items in the specified collection,
retrieving one item at a time, and executing the specified function once
for each item retrieved. The retrieve item is passed in as a parameter
to the function. A global, static or lambda function may be used.

```cpp
void funtionName()
{
    Ref<Array<String>> strArr = {"Joan","is","working","hard"};

    for_each(strArr, [](Ref<String> str){
        System::out->println(str->length());
    });
}
```

## Concurrency Control

### `sync_lock`

The ARO Library provides support for multithreading synchronization via
the `sync_lock` operation. The operation enables a referenced object to
be locked for exclusive access by the currently executing thread. Other
threads attempting to lock the same referenced object will be blocked
until the referenced object is unlocked. The referenced object is
automatically unlocked when the current thread exits the scope within
which the `sync_lock` operation was applied.

```cpp
void functionName(RObject obj)
{
    sync_lock(obj)
    {
        // do something
    }
}
```

## Program Startup

### `main_function`

The entry point to any program built using the ARO Library is the main
function. The name of the main function can be any valid identifier,
but it must have the following signature:

```cpp
void functName(RArray<String> args)
```

The “args” parameter is an array of strings containing all of the
arguments, if any, specified on the command line when the program is
executed. To designate a function as the program’s main function, use
the following syntax:

```cpp
main_function = functName; // to designate a global function, or

main_function = ClassName::functName; // to designate a static class member function
```

_Please note:_ it is a link-time error to specify a standard C++ `main` function within your application.
