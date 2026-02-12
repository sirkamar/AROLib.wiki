# interface Streamable

namespace [`aro::io`](aro-io)

_aro::Interface_ **&lt;-** _aro::io::Streamable_

using RStreamable&lt;T&gt; = Ref&lt;Streamable&lt;T&gt;&gt;

## <!-- horizontal separator -->

interface **`Streamable<T>`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Interface`](aro-core-Interface)**  

By implementing the `Streamable` interface, a class enables it instances to be
streamed, i.e. written to and read from an object data stream. Classes that do
not directly implement this interface cannot be streamed. Streamability is not
inherited by subclasses.

To allow subclasses of non-streamable classes to be streamed, the subclass may
assume responsibility for writing and reading the properties of the base class'
public, protected, and (if accessible via friendship or member functions)
private data members.

All classes implementing this interface **MUST** provide a no-argument constructor
so as to enable the Streamable API to re-create an object instance of the class
when reading from a stream. The constructor may be set as private access,
however, in such a case, interface `Streamable<T>` must be a **friend**.

## Protected Member Functions

### **virtual void readObject([RObjectInputStream](aro-io-ObjectInputStream) in) = 0**

Responsible for reading from the stream and restoring the
properties of the object, for its particular class.

**_Note:_** The `readObject` function doesn't actually violate the immutableness
of immutabe objects since it is in essence "constructing" the object. As such,
the `readObject` function is considered to be a pseudo-constructor.

### **virtual void writeObject([RObjectOutputStream](aro-io-ObjectOutputStream) out) = 0**

Responsible for writing the properties of the object, for its
particular class, to the stream so that the corresponding
`readObject` function can restore it.

### **virtual vlong getStreamVersionID()**

The Streamable API associates with each streamable class a version number,
called it's _streamVersionID_, which is checked when reading from a stream
to verify that the sender and receiver of a streamed object have classes
for that object that are compatible. If the receiver has a class for the
object that has a different _streamVersionID_ than that of the corresponding
sender's class, then the attempt to read from the stream will result in an
`IOException` due to class stream version mismatch. A streamable class can
override and implement the `getStreamVersionID` function to explicitly specify
its own _streamVersionID_ value. If a streamable class does not override the
`getStreamversionID` function to explicitly specifiy a _streamVersionID_, then
the streamable API will use a default _streamVersionID_ value for that class.
