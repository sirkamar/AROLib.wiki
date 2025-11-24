# class IndexException

_aro::Object_ **&lt;-** _aro::Exception_ **&lt;-** _aro::IndexException_

An IndexException is an exception thrown for the purpose of indicating an
attempt to access an invalid index (i.e. subscript) of an indexed object,
such as an Array, a List or a String.

## Public member functions

### `IndexException()`

creates a new IndexException with a default message

### `IndexException(int index)`

creates a new IndexException for a specified index

### `IndexException(RString msg)`

creates a new IndexException with a specified message

### `IndexException(RString msg, int index)`

creates a new IndexException with a specified message for a specified index
