# class Weak&lt;T&gt;

namespace [`aro`](aro)

_aro::Object_ **&lt;-** _aro::Weak&lt;T&gt;_

using RWeak&lt;T&gt; = Ref&lt;Weak&lt;T&gt;&gt;

## <!-- horizontal separator -->

class **`Weak<T>`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-core-Object)**  

The class `Weak` is provided by the ARO Core as a wrapper object
that maintains a weak reference to an instance of a class. The
reference is considered as “weak” because it is not monitored
by the _ARM facility_. Therefore, the existence of a weak
reference to an object will not prevent the automatic finalization
and deletion of memory allocated to that object. This is useful
especially as it relates to preventing the circular reference
problem (where two or more objects each hold active references
to the other and therefore prevents any of them from being
finalized and deleted even where none of them is ever otherwise
actively referenced again within the program).

## Public Constructors

### **Weak([Ref](aro-core-CoreUtils#reft)&lt;T&gt; obj)**

Constructs a weak reference to the specified object.

## Public Member Functions

### **[RString](aro-core-String) toString()**

Returns a string representation of the weak reference.

### **[Ref](aro-core-CoreUtils#reft)&lt;T&gt; get()**

Returns a reference to the object, if it hasn't been deleted,
otherwise returns `nullref`.
