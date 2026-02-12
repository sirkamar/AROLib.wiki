# class InputStream

namespace [`aro::io`](aro-io)

_aro::Object_ **&lt;-** _aro::io::InputStream_

using RInputStream = Ref&lt;InputStream&gt;

## <!-- horizontal separator -->

class **`InputStream`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-core-Object)**  

The class `InputStream` is the abstract base class all classes representing
an input stream of bytes. Applications that need to define a subclass of
InputStream must always provide a function that returns the next byte
of input.

## Public Constructors

### **InputStream()**

Default constructor.

## Public Member Functions

### **virtual vint read() = 0**

Reads and returns the next byte of data from the input stream. The byte is
returned as an integer value in the range `0` to `255`. If no byte is
available because the end of stream has ben reached, the value `-1`
is returened. This function blocks until input data is available,
the end of the stream is detected, or an exception is thrown.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vint read(RArray&lt;vint&gt; buf)**

Reads some number of bytes from the input stream and stores them into the
buffer array `buf`. The number of bytes actually read is returned as an
integer. This function blocks until input data is available, end of file
is detected, or an exception is thrown.

If the length of `buf` is zero, then no bytes are read and `0` is returned;
otherwise, there is an attempt to read at least one byte. If no byte is
available because the stream is at the end of the file, the value `-1` is
returned; otherwise, at least one byte is read and stored into `buf`.

The number of bytes read is, at most, equal to the length of `buf`.

**_@Throws_** [IOException](aro-io-IOException): If the first byte cannot
 be read for any reason other than the end of the file, if the input stream
 has been closed, or if some other I/O error occurs.

### **virtual vint read(RArray&lt;vint&gt; buf, vint offset, vint len)**

Reads up to `len` bytes of data from the input stream into an array of bytes.
An attempt is made to read as many as `len` bytes, but a smaller number may
be read. The number of bytes actually read is returned as an integer. This
function blocks until input data is available, end of file is detected, or
an exception is thrown.

If `len` is zero, then no bytes are read and `0` is returned; otherwise, there
is an attempt to read at least one byte. If no byte is available because the
stream is at end of file, the value `-1` is returned; otherwise, at least one
byte is read and stored into `buf`.

The number of bytes read is, at most, equal to `len`.

**_@Throws_** [IOException](aro-io-IOException): If the first byte cannot
 be read for any reason other than the end of the file, if the input stream
 has been closed, or if some other I/O error occurs.

**_@Throws_** [IndexException](aro-core-IndexException): If offset is negative,
 len is negative, or len is greater than buf->length - offset

### **virtual vlong skip(vlong n)**

Skips over and discards `n` bytes of data from this input stream. The `skip`
function may, for a variety of reasons, end up skipping over some smaller number
of bytes, possibly `0`. This may result from any of a number of conditions;
reaching end of file before n bytes have been skipped is only one possibility.
The actual number of bytes skipped is returned. If `n` is negative, the `skip`
function for class `InputStream` always returns `0`, and no bytes are skipped.
Subclasses may handle the negative value differently.

The `skip` function of this class creates a vint array and then repeatedly reads
into it until `n` bytes have been read or the end of the stream has been reached.
Subclasses are encouraged to provide a more efficient implementation of this
function. For instance, the implementation may depend on the ability to seek.

**_@Throws_** [IOException](aro-io-IOException): if the stream does not support
 seek, or if some other I/O error occurs.

### **virtual vint available()**

Returns an estimate of the number of bytes that can be read (or skipped over) from
this input stream without blocking by the next invocation of a function for this input
stream. The next invocation might be the same thread or another thread. A single read
or skip of this many bytes will not block, but may read or skip fewer bytes.

Note that while some implementations of `InputStream` will return the total number of
bytes in the stream, many will not. It is never correct to use the return value of
this function to allocate a buffer intended to hold all data in this stream.

A subclass' implementation of this function may choose to throw an
[`IOException`](aro-io-IOException) if this input stream has been closed by invoking
the [close()](aro-io-InputStream#virtual-void-close) function.

The `available` function for class `InputStream` always returns `0`.

This function should be overridden by subclasses.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void close()**

Closes this input stream and releases any system resources associated with the stream.

The `close` function of `InputStream` does nothing.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vbool markSupported()**

Tests if this input stream supports the `mark` and `reset` functions. Whether or not
`mark` and `reset` are supported is an invariant property of a particular input stream
instance. The `markSupported` function of `InputStream` returns `false`.

### **virtual void mark(vint limit)**

Marks the current position in this input stream. A subsequent call to the `reset`
function repositions this stream at the last marked position so that subsequent reads
re-read the same bytes. The `limit` arguments tells this input stream to allow that
many bytes to be read before the mark position gets invalidated.

The general contract of `mark` is that, if the function `markSupported` returns `true`,
the stream somehow remembers all the bytes read after the call to `mark` and stands
ready to supply those same bytes again if and whenever the function `reset` is called.
However, the stream is not required to remember any data at all if more than `limit`
bytes are read from the stream before `reset` is called.

Marking a closed stream should not have any effect on the stream.

The `mark` function of `InputStream` does nothing.

### **virtual void reset()**

Repositions this stream to the position at the time the `mark` function was last called on this input stream.

The general contract of `reset` is:

1. If the function `markSupported` returns `true`, then:
    - If the function `mark` has not been called since the stream was created, or the number of bytes read from
      the stream since `mark` was last called is larger than the argument to `mar`k at that last call, then an
      `IOException` might be thrown.
    - If such an `IOException` is not thrown, then the stream is reset to a state such that all the bytes read
      since the most recent call to `mark` (or since the start of the file, if `mark` has not been called) will
      be resupplied to subsequent callers of the `read` function, followed by any bytes that otherwise would have
      been the next input data as of the time of the call to `reset`.
2. If the function `markSupported` returns `false`, then:
    - The call to `reset` may throw an `IOException`.
    - If an `IOException` is not thrown, then the stream is reset to a fixed state that depends on the particular
      type of the input stream and how it was created. The bytes that will be supplied to subsequent callers of
      the `read` function depend on the particular type of the input stream.

The function `reset` for class `InputStream` does nothing except throw an `IOException`.

**_@Throws_** [IOException](aro-io-IOException): if this stream has not been marked or if the mark has been invalidated.
