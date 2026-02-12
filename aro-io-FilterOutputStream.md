# class FilterOutputStream

namespace [`aro::io`](aro-io)

_aro::Object_ **&lt;-** _aro::io::OutputStream_ **&lt;-** _aro::io::FilterOutputStream_

using RFilterOutputStream = Ref&lt;FilterOutputStream&gt;

## <!-- horizontal separator -->

class **`FilterOutputStream`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`OutputStream`](aro-io-OutputStream)**  

The class `FilterOutputStream` is the base class of all classes that filter output streams.
These streams sit on top of an already existing output stream (the underlying output stream)
which it uses as its basic sink of data, but possibly transforming the data along the way or
providing additional functionality.

The class `FilterOutputStream` itself simply overrides all functions of `OutputStream` with versions
that pass all requests to the underlying output stream. Subclasses of `FilterOutputStream` may
further override some of these functions as well as provide additional functions and data members.

## Protected Data Members

### **[ROutputStream](aro-io-OutputStream) out**

The underlying output stream to be filtered.

## Protected Constructors

### **FilterOutputStream([ROutputStream](aro-io-OutputStream) out)**

Constructs an output stream filter on top of the specified underlying output stream.

## Public Member Functions

### **virtual void write(vint b)**

Writes the specified byte to this output stream.

The `write` function of `FilterOutputStream` calls the `write` function of its underlying
output stream, that is, it performs `out->write(b)`.

**_@Overrides_** [write](aro-io-OutputStream#virtual-void-writevint-b--0) in class [OutputStream](aro-io-OutputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void write(RArray&lt;vint&gt; buf)**

Writes `buf->length` bytes to this output stream.

The `write` function of `FilterOutputStream` calls its `write` function of three arguments
with the arguments `buf`, `0`, and `buf->length`.

Note that this function does not call the one-argument `write` function of its underlying
stream with the single argument `b`.

**_@Overrides_** [write](aro-io-OutputStream#virtual-void-writerarrayvint-buf) in class [OutputStream](aro-io-OutputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vint write(RArray&lt;vint&gt; buf, vint offset, vint len)**

Writes `len` bytes from the specified array starting at `offset` to this output stream.

The `write` function of `FilterOutputStream` calls the `write` function of one argument on each byte
to output.

Note that this function does not call the `write` function of its underlying input stream with the
same arguments. Subclasses of `FilterOutputStream` should provide a more efficient implementation
of this function.

**_@Overrides_** [write](aro-io-OutputStream#virtual-void-writerarrayvint-buf-vint-offset-vint-len) in class [OutputStream](aro-io-OutputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

**_@Throws_** [IndexException](aro-core-IndexException): If offset is negative,
 len is negative, or len is greater than buf->length - offset

### **virtual void flush()**

Flushes this output stream and forces any buffered output bytes to be written out to the stream.

The `flush` function of `FilterOutputStream` calls the `flush` function of its underlying output stream.

**_@Overrides_** [flush](aro-io-OutputStream#virtual-void-flush) in class [OutputStream](aro-io-OutputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void close()**

Closes this output stream and releases any system resources associated with the stream.

The `close` function of `FilterOutputStream` calls its `flush` function, and then calls the `close`
function of its underlying output stream.

**_@Overrides_** [close](aro-io-OutputStream#virtual-void-close) in class [OutputStream](aro-io-OutputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.
