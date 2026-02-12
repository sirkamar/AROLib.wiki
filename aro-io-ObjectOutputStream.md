# class ObjectOutputStream

namespace [`aro::io`](aro-io)

_aro::Object_ **&lt;-** _aro::io::OutputStream_
 **&lt;-** _aro::io::FilterOutputStream_ **&lt;-** _aro::io::DataOutputStream_
 **&lt;-** _aro::io::ObjectOutputStream_

using RObjectOutputStream = Ref&lt;ObjectOutputStream&gt;

## <!-- horizontal separator -->

class **`ObjectOutputStream`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`DataOutputStream`](aro-io-DataOutputStream)**  

An `ObjectOutputStream` writes primitive data types and graphs of objects to an `OutputStream`.
The objects can be read (reconstituted) using an `ObjectInputStream`. Persistent storage of
objects can be accomplished by using a file for the stream. If the stream is a network socket
stream, the objects can be reconstituted on another host or in another process.

Only objects that support the `aro::io::Streamable` interface can be written to streams. The class
of each streamable object is encoded including the class name and a generated unique ID value for
the class, the values of the object's data members and arrays, and any other objects referenced
from the initial objects.

The function `writeObject` is used to write an object to the stream. Any object, including strings and
arrays, is written with `writeObject`. Multiple objects or primitives can be written to the stream.
The objects must be read back from the corresponding `ObjectInputstream` with the same types and in
the same order as they were written.

Primitive data types can also be written to the stream using the appropriate `write`**`X`** functions,
where **`X`** is the type name.

Implementing the `Streamable` interface allows object serialization to save and restore the entire
state of the object. Streamable classes must implement the following functions:

    virtual void writeObject(aro::io:RObjectOutputStream out);
    virtual void readObject(aro::io:RObjectInputStream out);

The functions should typically be of access type `protected`.

The `writeObject` function is responsible for writing the state of the object for its particular class
so that the corresponding `readObject` function can restore it. State is saved by writing the individual
data members to the `ObjectOutputStream` using the `writeObject` function or by using the appropriate functions
for primitive data types.

## Public Constructors

### **ObjectOutputStream([ROutputStream](aro-io-OutputStream) out)**

Constructs a `ObjectOutputStream` that uses the specified underlying `OutputStream`.

## Public Member Functions

## **virtual void writeObject([RObject](aro-core-Object) obj)**

Write the specified object to the ObjectOutputStream. The class of the object, a generated unique ID
value for the class, and calls the writeObject function of the class of the object to ensure the data members
of the class and all of its supertypes are written.

Exceptions are thrown for problems with the OutputStream and for classes that should not be serialized.
All exceptions are fatal to the OutputStream, which is left in an indeterminate state, and it is up to the
caller to ignore or recover the stream state.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.
