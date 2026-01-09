# interface Interface

_aro::Interface_

namespace [`aro`](aro)

interface **`Interface`**

The interface `Interface` is the base of all interfaces defined under the ARO Library. An interface is created by inheriting interface `Interface` directly or indirectly by inheriting previously declared interface. A class implementing an interface must be an `Object`-derived class. To implement an interface the C++ multiple inheritance syntax must be used.

There are no member functions or data members declared by interface Interface. It merely provides a common base to enable certain polymorphic capabilities required by the library.

**_Note:_** Interface provides virtual access to the member functions defined in class `Object`. As such class `Object` member functions such as [_`toString()`_](aro-Object#virtual-rstring-tostring) and [_`getType()`_](aro-Object#virtual-rstring-gettype-final) can be directly called from a reference to an interface type without having to first cast it to an `Object` or an `Object`-derived class reference.
