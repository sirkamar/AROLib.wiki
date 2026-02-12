# interface Interface

namespace [`aro`](aro)

_aro::Interface_  

## <!-- horizontal separator -->

interface **`Interface`**

The interface `Interface` is the base of all interfaces defined under
the ARO Library. An interface is created by extending (i.e. inheriting)
interface `Interface` directly or indirectly by extending a previously
declared interface. A class implementing an interface must be an
`Object`-derived class.

There are no member functions or data members declared by interface
Interface. It merely provides a common base to enable certain
polymorphic capabilities required by the library.

**_Note:_** Interface provides virtual access to the member functions
defined in class `Object`. As such class `Object` member functions
such as [_`toString()`_](aro-core-Object#virtual-rstring-tostring) and
[_`getType()`_](aro-core-Object#virtual-rstring-gettype-final) can be
directly called from a reference to an interface type without having
to first cast it to an `Object` or an `Object`-derived class reference.
