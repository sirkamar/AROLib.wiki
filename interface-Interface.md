**interface Interface**<br/>
_aro::Interface_

The interface Interface is the base of all interfaces defined under the ARO Library. An interface is created by inheriting interface Interface directly or indirectly. A class implementing an interface must be an Object-derived class. To implement an interface the C++ multiple inheritance syntax must be used.

There are no member functions or data members declared by interface Interface. It merely provides a common base to enable certain polymorphic capabilities required by the library.

**Note:**<br/>
It is a requirement that interfaces be inherited either directly or indirectly from Interface which will also provide virtual access to the member functions defined in class Object. As such member functions such as toString() and getType() can be directly called from a reference to an interface type without having to first cast it to an Object or an Object-derived class reference.

