**class Weak&lt;T&gt;**<br/>
_aro::Object_ **&lt;-** _aro::Weak&lt;T&gt;_<br/>

The template class Weak is provided by the ARO Core as a wrapper object that maintains a weak reference to an instance of a class. The reference is considered as “weak” because it is not monitored by the _ARM facility_. Therefore, the existence of a weak reference to an object will not prevent the automatic deletion of memory allocated to that object. This is useful especially as it relates to preventing the circular reference problem (where two or more objects each hold active references to the other and therefore prevents any of them from being finalized and deleted even where none of them is ever otherwise actively referenced again within the program).

**Public member function:**<br/>
`Weak(Ref<T> obj)`<br/>
Constructs a weak reference to the specified object.

<br/>

`RString toString()`<br/>
Returns a string representation of the weak reference.

<br/>

`Ref<T> get()`<br/>
Returns a reference to the object, if it hasn't been deleted, otherwise returns nullref.
