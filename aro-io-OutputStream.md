# class OutputStream

namespace [`aro::io`](aro-io)

_aro::Object_ **&lt;-** _aro::io::OutputStream_

using ROutputStream = Ref&lt;OutputStream&gt;

## <!-- horizontal separator -->

class **`OutputStream`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-core-Object)**  

The class `OutputStream` is the abstract base class all classes representing
an output stream of bytes. Applications that need to define a subclass of
OutputStream must always provide a function that writes one byte of output.

## Public Constructors

### OutputStream()

Default constructor.

## Public Member Functions

### **virtual void write(vint b) = 0**

Writes the specified byte to this output stream. The general contract for
`write` is that one byte is written to the output stream. The byte to be
written is the eight low-order bits of the argument `b`. The 24 high-order
bits of `b` are ignored.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.
 In particular, an IOException may be thrown if the output stream has
 been closed.

### **virtual void write(RArray&lt;vint&gt; buf)**

Writes length of `buf` bytes from the specified array to this output stream.
The general contract for `write(buf)` is that it should have exactly the same
effect as the call `write(buf, 0, buf->length)`.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void write(RArray&lt;vint&gt; buf, vint offset, vint len)**

Writes `len` bytes from the specified array starting at the specified `offset` to
this output stream. The general contract for `write(buf, offset, len)` is that some
of the bytes in the array `buf` are written to the output stream in order; element
`buf[offset]` is the first byte written and `buf[offset+len-1]` is the last byte
written by this operation. The `write` function of `OutputStream` calls the `write`
function of one argument on each of the bytes to be written out. Subclasses are
encouraged to override this function and provide a more efficient implementation.

If `offset` is negative, or `len` is negative, or `offset+len` is greater than the
length of the array `buf`, then an `IndexException` is thrown.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs. In
 particular, an IOException is thrown if the output stream is closed.

**_@Throws_** [IndexException](aro-core-IndexException): If offset is negative,
 len is negative, or len is greater than buf->length - offset

### **virtual void flush()**

Flushes this output stream and forces any buffered output bytes to be written out.
The general contract of `flush` is that calling it is an indication that, if any bytes
previously written have been buffered by the implementation of the output stream, such
bytes should immediately be written to their intended destination.

If the intended destination of this stream is an abstraction provided by the underlying
operating system, for example a file, then flushing the stream guarantees only that bytes
previously written to the stream are passed to the operating system for writing; it does
not guarantee that they are actually written to a physical device such as a disk drive.

The `flush` function of `OutputStream` does nothing.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void close()**

Closes this output stream and releases any system resources associated with this stream.
The general contract of `close` is that it closes the output stream. A closed stream
cannot perform output operations and cannot be reopened.

The `close` method of `OutputStream` does nothing.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.
