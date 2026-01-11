# class Bool

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Bool_

**Implements interfaces:**  
aro::Cloneable&lt;aro::Bool&gt;, aro::Comparable&lt;aro::Bool&gt;, aro::io::Streamable&lt;aro::Bool&gt;

using RBool = Ref&lt;Bool&gt;;

##

class Bool  
&nbsp;&nbsp;&nbsp;&nbsp;extends [`Number`](aro-Number)  
&nbsp;&nbsp;&nbsp;&nbsp;implements [`Cloneable`](aro-Cloneable)`<`[`Bool`](aro-Bool)`>`, [`Comparable`](aro-Comparable)`<`[`Bool`](aro-Bool)`>`, `Streamable <`[`Bool`](aro-Bool)`>`

The class `Bool` is an object wrapper class for the primitive `vbool` type. The class enables the programmer to use boolean data where an object data type is required by wrapping the boolean value in a `Bool` object.

## Public Data Members

### **static const [RBool](aro-Bool) IS_TRUE**

a constant `Bool` object with the value `true`

### **static const [RBool](aro-Bool) IS_FALSE**

a constant `Bool` object with the value `false`

## Public Constructors

### **Bool(vbool val)**

creates a `Bool` object representing the given `vbool` value. Note it is generally a better choice to use the `valueOf(vbool)` function as it is likely to have a much better time and space performance.

### **Bool([RString](aro-String) str)**

creates a `Bool` object representing the value `true` if the string argument is not null and is equal, ignoring case, to the string "true", otherwise represents `false`.

## Public Member Functions

### **virtual vint hashCode()**

returns the hash code for this `Bool` object, i.e. the integer 1231 if this object represents `true`, or the integer 1237 if this object represents `false`.

**_@Overrides_** [hashCode](aro-Object#virtual-vint-hashcode) in class [Object](aro-Object)

### **virtual vbool boolValue()**

### **virtual [RObject](aro-Object) clone()**

Creates and returns a copy of this `Bool` object instance.

**_@Overrides_** [clone](aro-Object#virtual-robject-clone) in class [Object](aro-Object)

returns the value of the `Bool` object as a primitive vbool type value.

### **virtual [RString](aro-String) toString()**

returns the string "true" if the `Bool` object’s value is `true` otherwise returns the string "false".

**_@Overrides_** [toString](aro-Object#virtual-rstring-tostring) in class [Object](aro-Object)

### **virtual vbool equals([RObject](aro-Object) obj)**

returns `true` if and only if `type_of<Bool>(obj)` returns `true` and the boolean values of both objects are equal.

**_@Overrides_** [equals](aro-Object#virtual-bool-equalsrobject-obj) in class [Object](aro-Object)

### **virtual vint compareTo([RBool](aro-Bool) b)**

compares this `Bool` object with the specified `Bool` object. Returns zero if this object represents the same boolean value as the argument, 1 if this object represents `true` and the argument represents `false`, and -1 value if this object represents `false` and the argument represents `true`.

**_@Overrides_** [compareTo](aro-Comparable#virtual-int-comparetoreft-obj--0) in interface [Comparable](aro-Comparable)&lt;[Bool](aro-Bool)&gt;

### **static vint compare(vbool x, vbool y)**

compares two primitive vbool type values.

### **static [RBool](aro-Bool) valueOf([RString](aro-String) str)**

returns a `Bool` object containing the bool value `true` if the string value, ignoring case, equals “true”. All other values, including nullref, evaluates to `false`.

### **static [RBool](aro-Bool) valueOf(vbool val)**

returns a `Bool` object containing the given boolean value

### **static vbool parse([RString](aro-String) str)**

returns the boolean value `true` if the string value, ignoring case, equals "true". All other values, including `nullref`, evaluates to `false`.

### Protected Member Functions

### **virtual void readObject(io::RObjectInputStream s)**

reads the `Bool` object’s properties from the specified ObjectInputStream.

**_@Throws_** IOException: error occurred while reading from stream.  
**_@Overrides_** readObject in interface io::Streamable&lt;[Bool](aro-Bool)&gt;

### **virtual void writeObject(io::RObjectOutputStream s)**

writes the `Bool` object’s properties to the specified ObjectOutputStream.

**_@Throws_** IOException: error occurred while writing to the stream.  
**_@Overrides_** writeObject in interface io::Streamable&lt;[Bool](aro-Bool)&gt;
