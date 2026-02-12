# class Bool

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Bool_

**Implements interfaces:**  
aro::Comparable&lt;aro::Bool&gt;, aro::io::Streamable&lt;aro::Bool&gt;

using RBool = Ref&lt;Bool&gt;

## <!-- horizontal separator -->

class **`Bool`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Number`](aro-core-Number)**  
&nbsp;&nbsp;&nbsp;&nbsp;implements **[`Comparable`](aro-core-Comparable)`<`[`Bool`](aro-core-Bool)`>`**,
 **[`Streamable`](aro-io-Streamable)`<`[`Bool`](aro-core-Bool)`>`**

The class `Bool` is an immutable object wrapper class for the primitive `vbool` type.
The class enables the programmer to use primitive `vbool` data where an
object data type is required by wrapping the boolean value in a `Bool` object.

## Public Data Members

### **static const [RBool](aro-core-Bool) TRUE_REF**

a constant `Bool` object with the value `true`

### **static const [RBool](aro-core-Bool) FALSE_REF**

a constant `Bool` object with the value `false`

## Public Constructors

### **Bool(vbool val)**

constructs a newly allocated instance of `Bool` representing
the given `vbool` value. Note it is generally a better choice
to use the `valueOf(vbool)** function as it is likely to have
a much better time and space performance.

### **Bool([RString](aro-core-String) str)**

constructs a newly allocated instance of `Bool` representing
the value `true` if the string argument is not null and is equal,
ignoring case, to the string "true", otherwise represents `false`.

## Public Member Functions

### **virtual vint hashCode()**

returns the hash code for this `Bool` object, i.e. the integer 1231
if this object represents `true`, or the integer 1237 if this object
represents `false`.

**_@Overrides_** [hashCode](aro-core-Object#virtual-vint-hashcode) in class [Object](aro-core-Object)

### **virtual vbool boolValue()**

returns the value of the `Bool` object as a primitive `vbool` type value.

### **virtual [RString](aro-core-String) toString()**

returns the string "true" if the `Bool` object’s value is `true`
otherwise returns the string "false".

**_@Overrides_** [toString](aro-core-Object#virtual-rstring-tostring) in class [Object](aro-core-Object)

### **virtual vbool equals([RObject](aro-core-Object) obj)**

returns `true` if and only if `type_of<Bool>(obj)** returns `true`
and the boolean values of both objects are equal.

**_@Overrides_** [equals](aro-core-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-core-Object)

### **virtual vint compareTo([RBool](aro-core-Bool) b)**

compares this `Bool` object with the specified `Bool` object.
Returns zero if this object represents the same boolean value
as the argument, 1 if this object represents `true` and the
argument represents `false`, and -1 value if this object represents
`false` and the argument represents `true`.

**_@Overrides_** [compareTo](aro-core-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-core-Comparable)&lt;[Bool](aro-core-Bool)&gt;

### **static vint compare(vbool x, vbool y)**

compares two primitive vbool type values.

### **static [RBool](aro-core-Bool) valueOf([RString](aro-core-String) str)**

returns a `Bool` object containing the bool value `true` if the
string value, ignoring case, equals “true”. All other values,
including nullref, evaluates to `false`.

### **static [RBool](aro-core-Bool) valueOf(vbool val)**

returns a `Bool` object containing the given boolean value

### **static vbool parse([RString](aro-core-String) str)**

returns the boolean value `true` if the string value,
ignoring case, equals "true". All other values, including
`nullref`, evaluates to `false`.

### Protected Member Functions

### **virtual void readObject([RObjectInputStream](aro-io-ObjectInputStream) in)**

reads the `Bool` object’s properties from the specified ObjectInputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while reading from stream.  
**_@Overrides_** [readObject](aro-io-Streamable#virtual-void-readobjectrobjectinputstream-in--0) in interface [Streamable](aro-io-Streamable)&lt;[Bool](aro-core-Bool)&gt;

### **virtual void writeObject([RObjectOutputStream](aro-io-ObjectOutputStream) out)**

writes the `Bool` object’s properties to the specified ObjectOutputStream.

**_@Throws_** [IOException](aro-io-IOException): error occurred while writing to the stream.  
**_@Overrides_** [writeObject](aro-io-Streamable#virtual-void-writeobjectrobjectoutputstream-out--0) in interface [Streamable](aro-io-Streamable)&lt;[Bool](aro-core-Bool)&gt;
