**class IndexException**<br/>
_aro::Object_ **&lt;** _aro::Exception_ **&lt;** _aro::IndexException_

An IndexException is an exception thrown for the purpose of indicating an attempt to access an invalid index (i.e. subscript) of an indexed object, such as an Array, a List or a String.

**Public member functions:**<br/>
`IndexException()`<br/>
creates a new IndexException with a default message

<br/>

`IndexException(int index)`<br/>
creates a new IndexException for a specified index

<br/>

`IndexException(RString msg)`<br/>
creates a new IndexException with a specified message

<br/>

`IndexException(RString msg, int index)`<br/>
creates a new IndexException with a specified message for a specified index
