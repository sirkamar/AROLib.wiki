# class DataInputStream

namespace [`aro::io`](aro-io)

_aro::Object_ **&lt;-** _aro::io::InputStream_ **&lt;-**
 _aro::io::FilterInputStream_ **&lt;-** _aro::io::DataInputStream_

using RDataInputStream = Ref&lt;DataInputStream&gt;

## <!-- horizontal separator -->

class **`DataInputStream`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`FilterInputStream`](aro-io-FilterInputStream)**  

A data input stream lets an application read primitive data types from an underlying input stream
in a machine-independent way. An application uses a data output stream to write data that can
later be read by a data input stream.

`DataInputStream` is not necessarily safe for multithreaded access. Thread safety is optional and
is the responsibility of users of functions in this class.

## Public Constructors

### **DataInputStream([RInputStream](aro-io-InputStream) in)**

Constructs a `DataInputStream` that uses the specified underlying `InputStream`.

## Public Member Functions

### **virtual vint read(RArray&lt;vint&gt; buf) final**

Reads some number of bytes from the contained input stream and stores them into the array `buf`.
The number of bytes actually read is returned as an integer. This function blocks until input data
is available, end of file is detected, or an exception is thrown.

If `buf` is equal to `nullref`, a `NullException` is thrown. If the length of `buf` is zero, then
no bytes are read and `0` is returned; otherwise, there is an attempt to read at least one byte.
If no byte is available because the stream is at end of file, the value `-1` is returned;
otherwise, at least one byte is read and stored into `buf`.

The `read(buf)` function has the same effect as:

```cpp
   read(buf, 0, b->length)
```

**_@Overrides_** [read](aro-io-FilterInputStream#virtual-vint-readrarrayvint-buf) in class [FilterInputStream](aro-io-FilterInputStream)

**_@Throws_** [IOException](aro-io-IOException): if the first byte cannot be read for any reason other than end of file, the stream has been closed and the underlying input stream does not support reading after close, or another I/O error occurs.

### **virtual vint read(RArray&lt;vint&gt; buf, vint offset, vint len) final**

Reads up to `len` bytes of data from the contained input stream into an array of bytes.
An attempt is made to read as many as `len` bytes, but a smaller number may be read,
possibly zero. The number of bytes actually read is returned as an integer.

This function blocks until input data is available, end of file is detected, or an
exception is thrown.

If `len` is zero, then no bytes are read and `0` is returned; otherwise, there is an
attempt to read at least one byte. If no byte is available because the stream is at
end of file, the value `-1` is returned; otherwise, at least one byte is read and
stored into `buf`.

**_@Overrides_** [read](aro-io-FilterInputStream#virtual-vint-readrarrayvint-buf-vint-offset-vint-len) in class [FilterInputStream](aro-io-FilterInputStream)

**_@Throws_** [IOException](aro-io-IOException): if the first byte cannot be read for any reason other than end of file, the stream has been closed and the underlying input stream does not support reading after close, or another I/O error occurs.

**_@Throws_** [IndexException](aro-core-IndexException): If offset is negative,
 len is negative, or len is greater than buf->length - offset

### **virtual void readFully(RArray&lt;vint&gt; buf) final**

Reads some bytes from an input stream and stores them into the array `buf`. The number of bytes
read is equal to the length of `buf`.

This function blocks until one of the following conditions occurs:

- `b->length` bytes of input data are available, in which case a normal return is made.
- End of file is detected, in which case an `EOFException` is thrown.
- An I/O error occurs, in which case an `IOException` other than `EOFException` is thrown.

If `buf` is equal to `nullref`, a `NullException` is thrown. If `buf->length` is zero, then
no bytes are read. Otherwise, the first byte read is stored into element `buf[0]`, the next
one into `buf[1]`, and so on. If an exception is thrown from this function, then it may be that
some but not all bytes of `buf` have been updated with data from the input stream.

Bytes for this operation are read from the contained input stream.

**_@Throws_** [EOFException](aro-io-EOFException): if this stream reaches the end before reading all the bytes.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void readFully(RArray&lt;vint&gt; buf, vint offset, vint len) final**

Reads `len` bytes from an input stream.

This function blocks until one of the following conditions occurs:

- `len` bytes of input data are available, in which case a normal return is made.
- End of file is detected, in which case an `EOFException` is thrown.
- An I/O error occurs, in which case an `IOException` other than `EOFException` is thrown.

If `buf` is equal to `nullref`, a `NullException` is thrown. If `offset` is negative, or `len` is negative,
or `offset+len` is greater than the length of the array `buf`, then an `IndexException` is thrown. If `len`
is zero, then no bytes are read. Otherwise, the first byte read is stored into element `buf[offset]`, the next
one into `buf[offset+1]`, and so on. The number of bytes read is, at most, equal to `len`.

**_@Throws_** [EOFException](aro-io-EOFException): if this stream reaches the end before reading all the bytes.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vint skipBytes(vint n) final**

Makes an attempt to skip over n bytes of data from the input stream, discarding the skipped bytes. However,
it may skip over some smaller number of bytes, possibly zero. This may result from any of a number of conditions;
reaching end of file before n bytes have been skipped is only one possibility. This function never throws an
`EOFException`. The actual number of bytes skipped is returned.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vbool readBool() final**

Reads one input byte and returns `true` if that byte is nonzero, `false` if that byte is zero.

This function is suitable for reading the byte written by the `writeBool` function of class `DataOutputStream`.

**_@Throws_** [EOFException](aro-io-EOFException): if this stream reaches the end before reading all the bytes.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vchar readChar() final**

Reads two input bytes and returns a character value.

This function is suitable for reading bytes written by the `writeChar` function of class `DataOutputStream`.

**_@Throws_** [EOFException](aro-io-EOFException): if this stream reaches the end before reading all the bytes.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vint readInt() final**

Reads four input bytes and returns an integer value.

This function is suitable for reading bytes written by the `writeInt` function of class `DataOutputStream`.

**_@Throws_** [EOFException](aro-io-EOFException): if this stream reaches the end before reading all the bytes.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vlong readLong() final**

Reads eight input bytes and returns a long integer value.

This function is suitable for reading bytes written by the `writeLong` function of class `DataOutputStream`.

**_@Throws_** [EOFException](aro-io-EOFException): if this stream reaches the end before reading all the bytes.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vshort readShort() final**

Reads two input bytes and returns a short integer value.

This function is suitable for reading the bytes written by the `writeShort` function of class `DataOutputStream`.

**_@Throws_** [EOFException](aro-io-EOFException): if this stream reaches the end before reading all the bytes.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vfloat readFloat() final**

Reads four input bytes and returns a floating decimal value. It does this by first constructing
an integer value in exactly the manner of the `readInt` function, then converting this integer value
to a floating decimal in exactly the manner of the function `Float::intBitsToFloat`. This function is suitable for
reading bytes written by the `writeFloat` function of class `DataOutputStream`.

**_@Throws_** [EOFException](aro-io-EOFException): if this stream reaches the end before reading all the bytes.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vdouble readDouble() final**

Reads eight input bytes and returns a double floating decimal value. It does this by first constructing
a long integer value in exactly the manner of the `readLong` function, then converting this long integer value
to a double floating decimal in exactly the manner of the function `Double::longBitsToDouble`. This function is
suitable for reading bytes written by the `writeDouble` function of class `DataOutputStream`.

**_@Throws_** [EOFException](aro-io-EOFException): if this stream reaches the end before reading all the bytes.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.
