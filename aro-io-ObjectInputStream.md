# class ObjectInputStream

namespace [`aro::io`](aro-io)

_aro::Object_ **&lt;-** _aro::io::InputStream_
 **&lt;-** _aro::io::FilterInputStream_ **&lt;-** _aro::io::DataInputStream_
 **&lt;-** _aro::io::ObjectInputStream_

using RObjectInputStream = Ref&lt;ObjectInputStream&gt;

## <!-- horizontal separator -->

class **`ObjectInputStream`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`DataInputStream`](aro-io-DataInputStream)**  

An `ObjectInputStream` deserializes primitive data and objects previously written using an `ObjectOutputStream`.

`ObjectOutputStream` and `ObjectInputStream` can provide an application with persistent storage for graphs of
objects when used with a `FileOutputStream` and `FileInputStream` respectively. `ObjectInputStream` is used to
recover those objects previously serialized. Other uses include passing objects between hosts using a socket
stream or for marshaling and unmarshaling arguments and parameters in a remote communication system.

`ObjectInputStream` ensures that the types of all objects in the graph created from the stream match the
classes present within the application. Classes are loaded as required using the standard mechanisms.

Only objects that support the `aro::io::Streamable` interface can be read from streams.

The function `readObject` is used to read an object from the stream. The ARO Library's type casting should be
used to get the desired type. In ARO Library based applications, strings and arrays are objects and are
treated as objects during serialization. When read they need to be cast to the expected type.

Primitive data types can be read from the stream using the appropriate `read`**`X`** function, where **`X`** is the type name.

Reading an object is analogous to running the constructors of a new object. Memory is allocated for the object,
no-arg constructors are invoked, and then the `readObject` function for the class of the object in the stream is invoked.

Implementing the `Streamable` interface allows object serialization to save and restore the entire state of the object.
Streamable classes must implement the following functions:

    virtual void writeObject(aro::io:RObjectOutputStream out);
    virtual void readObject(aro::io:RObjectInputStream out);

The functions should typically be of access type `protected`.

The `readObject` function is responsible for reading and restoring the state of the object for its particular class
using data written to the stream by the corresponding `writeObject` function. State is restored by reading data from
the `ObjectInputStream` for the individual data members and making assignments to the appropriate data members of the object.

## Public Constructors

### **ObjectInputStream([RInputStream](aro-io-InputStream) in)**

Constructs a `ObjectInputStream` that uses the specified underlying `InputStream`.

## Public Member Functions

## **virtual [RObject](aro-core-Object) readObject()**

Read an object from the ObjectInputStream. The class of the object, the signature of the class, and the values of
the non-transient and non-static data members of the class and all of its supertypes are read. Default deserializing for
a class can be overridden using the writeObject and readObject functions. Objects referenced by this object are read
transitively so that a complete equivalent graph of objects is reconstructed by readObject.

The root object is completely restored when all of its data members and the objects it references are completely restored.
At this point the object validation callbacks are executed in order based on their registered priorities. The callbacks
are registered by objects (in the readObject special functions) as they are individually restored.

Exceptions are thrown for problems with the InputStream and for classes that should not be deserialized. All exceptions
are fatal to the InputStream and leave it in an indeterminate state; it is up to the caller to ignore or recover the
stream state.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.
