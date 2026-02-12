# class System

namespace [`aro`](aro)

_aro::Object_ **&lt;** _aro::System_

## <!-- horizontal separator -->

class **`System`** final  
&nbsp;&nbsp;&nbsp;&nbsp;extends **[`Object`](aro-core-Object)**  

The class `System` contains several useful data members and
member functions. It cannot be instantiated. Among the
facilities provided by class `System` are access to the
standard input, standard output, and standard error output
streams; a means to safely terminate an application at any
time; and a utility member function for retrieving the current
time.

## Public Data Members

### **static const io::RInputStream in**

The "standard" input stream. This stream is already open and ready to supply data. Typically, this stream corresponds to keyboard input or another input source specified by the host environment or user.

### **static const io::RPrintStream out**

The "standard" output stream. This stream is already open and ready to accept output data. Typically, this stream corresponds to display output or another output destination specified by the host environment or user.

### **static const io::RPrintStream err**

The "standard" error output stream. This stream is already open and ready to accept output data. Typically, this stream corresponds to display output or another output destination specified by the host environment or user. By convention, this output stream is used to display error messages or other information that should come to the immediate attention of a user even if the principal output stream, the value of the variable “out”, has been redirected to a file or other destination that is typically not continuously monitored.

## Public Member Functions

### **static void exit(int status)**

Terminates the currently running application. The argument serves as a status code; by convention, a nonzero status code indicates abnormal termination.

### **static long currentTime()**

Returns the current time in milliseconds. Note that the value returned is the total number of milliseconds between the current time and midnight, January 1, 1970.

### **static void setIn(io::RInputStream s)**

Reassigns the "standard" input stream.

### **static void setOut(io::RPrintStream s)**

Reassigns the "standard" output stream.

### **static void setErr(io::RPrintStream s)**

Reassigns the "standard" error output stream.
