# class DataOutputStream

namespace [`aro::io`](aro-io)

_aro::Object_ **&lt;-** _aro::io::OutputStream_ **&lt;-**
 _aro::io::FilterOutputStream_ **&lt;-** _aro::io::DataOutputStream_

using RDataOutputStream = Ref&lt;DataOutputStream&gt;

## <!-- horizontal separator -->

class **`DataOutputStream`**  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`FilterOutputStream`](aro-io-FilterOutputStream)**  

A data output stream lets an application write primitive data types to an output stream
in a portable way. An application can then use a data input stream to read the data back in.

## Protected Data Members

### **vint written**

The number of bytes written to the data output stream so far. If this counter overflows,
it will be wrapped to `Integer::MAX_VALUE`.

## Public Constructors

### **DataOutputStream([ROutputStream](aro-io-OutputStream) out)**

Constructs a `DataOutputStream` that uses the specified underlying `OutputStream`.
The counter `written` is set to zero.

## Public Member Functions

### **virtual vint write(vint b)**

Writes the specified byte (the low eight bits of the argument `b`) to the underlying output stream.
If no exception is thrown, the counter written is incremented by `1`.

**_@Overrides_** [write](aro-io-OutputStream#virtual-void-writevint-b--0) in class [OutputStream](aro-io-OutputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual vint write(RArray&lt;vint&gt; buf, vint offset, vint len)**

Writes `len` bytes from the specified array starting at `offset` to the underlying output stream.
If no exception is thrown, the counter `written` is incremented by `len`.

**_@Overrides_** [write](aro-io-FilterOutputStream#virtual-vint-writerarrayvint-buf-vint-offset-vint-len) in class [FilterOutputStream](aro-io-FilterOutputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

**_@Throws_** [IndexException](aro-core-IndexException): If offset is negative,
 len is negative, or len is greater than buf->length - offset

### **virtual void flush()**

Flushes this data output stream. This forces any buffered output bytes to be written out to the stream.

The `flush` function of `DataOutputStream` calls the `flush` function of its underlying output stream.

**_@Overrides_** [flush](aro-io-FilterOutputStream#virtual-void-flush) in class [FilterOutputStream](aro-io-FilterOutputStream)

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void writeBool(vbool val) final**

Writes a boolean to the underlying output stream as a 1-byte value. The value `true` is written
out as the value `1`; the value `false` is written out as the value `0`. If no exception is thrown,
the counter `written` is incremented by `1`.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void writeChar(vchar val) final**

Writes a character to the underlying output stream as a 2-byte value, high byte first. If no
exception is thrown, the counter `written` is incremented by `2`.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void writeInt(vint val) final**

Writes an integer to the underlying output stream as four bytes, high byte first. If no
exception is thrown, the counter `written` is incremented by `4`.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void writeLong(vlong val) final**

Writes a long integer to the underlying output stream as eight bytes, high byte first. In no
exception is thrown, the counter `written` is incremented by `8`.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void writeShort(vshort val) final**

Writes a short integer to the underlying output stream as two bytes, high byte first. If no
exception is thrown, the counter `written` is incremented by `2`.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void writeFloat(vfloat val) final**

Converts the `vfloat` argument to an integer using the `Float::floatToIntBits` function,
and then writes that integer value to the underlying output stream as a 4-byte quantity,
high byte first. If no exception is thrown, the counter `written` is incremented by `4`.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.

### **virtual void writeDouble(vdouble val) final**

Converts the `vdouble` argument to a long integer using the `Double::doubleToLongBits` function,
and then writes that long integer value to the underlying output stream as an 8-byte quantity,
high byte first. If no exception is thrown, the counter `written` is incremented by `8`.

**_@Throws_** [IOException](aro-io-IOException): if an I/O error occurs.
