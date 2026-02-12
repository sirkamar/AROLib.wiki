# class FilterInputStream

namespace [`aro::io`](aro-io)

_aro::Object_ **&lt;-** _aro::io::InputStream_ **&lt;-** _aro::io::FilterInputStream_

using RFilterInputStream = Ref&lt;FilterInputStream&gt;

## <!-- horizontal separator -->

class **`FilterInputStream`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`InputStream`](aro-io-InputStream)**  

The class `FilterInputStream` is the base class of all classes that filter input streams.
These streams contains some other input stream, which it uses as its basic source of data,
possibly transforming the data along the way or providing additional functionality. The class
`FilterInputStream` itself simply overrides all functions of `InputStream` with versions that pass
all requests to the contained input stream. Subclasses of `FilterInputStream` may further
override some of these functions and may also provide additional functions and data members.

## Protected Data Members

### **[RInputStream](aro-io-InputStream) in**

The underlying output stream to be filtered.

## Protected Constructors

### **FilterInputStream([RInputStream](aro-io-InputStream) in)**

Constructs an input stream filter on top of the specified underlying input stream.

## Public Member Functions

### **virtual vint read()**

Reads the next byte of data from this input stream. The value byte is returned as an
integer in the range `0` to `255`. If no byte is available because the end of the stream
has been reached, the value `-1` is returned. This function blocks until input data is
available, the end of the stream is detected, or an exception is thrown.

This function simply performs `in->read()` and returns the result.

**_@Overrides_** [read](aro-io-InputStream#virtual-vint-read--0) in class [InputStream](aro-io-InputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vint read(RArray&lt;vint&gt; buf)**

Reads up to `buf->length` bytes of data from this input stream into an array.
This function blocks until some input is available.

This function simply performs the call `read(buf, 0, buf->length)` and returns
the result. It is important that it does not do `in->read(buf)` instead;
certain subclasses of `FilterInputStream` depend on the implementation
strategy actually used.

**_@Overrides_** [read](aro-io-InputStream#virtual-vint-readrarrayvint-buf) in class [InputStream](aro-io-InputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vint read(RArray&lt;vint&gt; buf, vint offset, vint len)**

Reads up to `len` bytes of data from this input stream into an array.
If `len` is not zero, the function blocks until some input is available;
otherwise, no bytes are read and `0` is returned.

This function simply performs `in->read(buf, offset, len)` and returns the result.

**_@Overrides_** [read](aro-io-InputStream#virtual-vint-readrarrayvint-buf-vint-offset-vint-len) in class [InputStream](aro-io-InputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

**_@Throws_** [IndexException](aro-core-IndexException): If offset is negative,
 len is negative, or len is greater than buf->length - offset

### **virtual vlong skip(vlong n)**

Skips over and discards n bytes of data from the input stream. The `skip` function may,
for a variety of reasons, end up skipping over some smaller number of bytes, possibly `0`.
The actual number of bytes skipped is returned.

This function simply performs `in->skip(n)`.

**_@Overrides_** [skip](aro-io-InputStream#virtual-vlong-skipvlong-n) in class [InputStream](aro-io-InputStream)

**_@Throws_** [IOException](aro-io-IOException): if the stream does not support
 seek, or if some other I/O error occurs.

### **virtual vint available()**

Returns an estimate of the number of bytes that can be read (or skipped over) from
this input stream without blocking by the next caller of a function for this input stream.
The next caller might be the same thread or another thread. A single read or skip of
this many bytes will not block, but may read or skip fewer bytes.

This function returns the result of `in->available()`.

**_@Overrides_** [available](aro-io-InputStream#virtual-vint-available) in class [InputStream](aro-io-InputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void close()**

Closes this input stream and releases any system resources associated with the stream.

This function simply performs `in->close()`.

**_@Overrides_** [close](aro-io-InputStream#virtual-void-close) in class [InputStream](aro-io-InputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vbool markSupported()**

Tests if this input stream supports the mark and reset functions.

This function simply performs `in->markSupported()`.

**_@Overrides_** [markSupported](aro-io-InputStream#virtual-vbool-marksupported) in class [InputStream](aro-io-InputStream)

### **virtual void mark(vint limit)**

Marks the current position in this input stream. A subsequent call to the `reset` function
repositions this stream at the last marked position so that subsequent reads re-read the
same bytes.

The `limit` argument tells this input stream to allow that many bytes to be read before
the mark position gets invalidated.

This function simply performs `in->mark(limit)`.

**_@Overrides_** [mark](aro-io-InputStream#virtual-void-markvint-limit) in class [InputStream](aro-io-InputStream)

### **virtual void reset()**

Repositions this stream to the position at the time the `mark` function was last called
on this input stream.

This function simply performs `in->reset()`.

Stream marks are intended to be used in situations where you need to read ahead a little
to see what's in the stream. Often this is most easily done by invoking some general parser.
If the stream is of the type handled by the parse, it just chugs along happily. If the stream
is not of that type, the parser should toss an exception when it fails. If this happens within
`limit` bytes, it allows the outer code to reset the stream and try another parser.

**_@Overrides_** [reset](aro-io-InputStream#virtual-void-reset) in class [InputStream](aro-io-InputStream)

**_@Throws_** [IOException](aro-io-IOException): if this stream has not been marked or if the mark has been invalidated.
