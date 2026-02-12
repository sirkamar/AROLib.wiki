# Input/Output

The IO Namespace contains the classes and interfaces that are responsible
for performing input and output operations. These include, but are not
limited to, input from and output to files, databases, and network
connections.

## Interface Summary

Name | Description
--- | ---
[Streamable&lt;T&gt;](aro-io-Streamable) | Interface used to register a class with the Streamable API to enable its instances to be read from an `ObjectInputStream` and written to and `ObjectOutputStream`.

## Class Summary

Name | Description
--- | ---
[InputStream](aro-io-InputStream) | The abstract base class of all classes representing an input stream of bytes.
[OutputStream](aro-io-OutputStream) | The abstract base class of all classes representing an output stream of bytes.
[DataInputStream](aro-io-DataInputStream) | Allows reading primitive data types from an underlying input stream in a  a portable way.
[DataOutputStream](aro-io-DataOutputStream) | Allows writing primitive data types to an underlying output stream in a portable way.
[FilterInputStream](aro-io-FilterInputStream) | The base class of all classes that filter input streams.
[FilterOutputStream](aro-io-FilterOutputStream) | The base class of all classes that filter output streams.
[ObjectInputStream](aro-io-ObjectInputStream) | Reads primitive data and objects previously written using an `ObjectOutputStream`.
[ObjectOutputStream](aro-io-ObjectOutputStream) | Writes primitive data types and objects that can be read using an `ObjectInputStream`.

## Exception Summary

Name | Description
--- | ---
[IOException](aro-io-IOException) | Thrown to signal that an input/output error of some sort has occurred.
[EOFException](aro-io-EOFException) | Thrown to signal that an attempt to read from a stream that has no further data has occurred.
