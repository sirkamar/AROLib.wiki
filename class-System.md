**class System final**<br/>
_aro::Object_ **&lt;** _aro::System_

The class System contains several useful data members and member functions. It cannot be instantiated. Among the facilities provided by class System are access to the standard input, standard output, and standard error output streams; a means to safely terminate an application at any time; and a utility member function for retrieving the current time.

**Public data members:**<br/>
`static const io::RInputStream in`<br/>
The "standard" input stream. This stream is already open and ready to supply data. Typically, this stream corresponds to keyboard input or another input source specified by the host environment or user.

<br/>

`static const io::RPrintStream out`<br/>
The "standard" output stream. This stream is already open and ready to accept output data. Typically, this stream corresponds to display output or another output destination specified by the host environment or user.

<br/>

`static const io::RPrintStream err`<br/>
The "standard" error output stream. This stream is already open and ready to accept output data. Typically, this stream corresponds to display output or another output destination specified by the host environment or user. By convention, this output stream is used to display error messages or other information that should come to the immediate attention of a user even if the principal output stream, the value of the variable “out”, has been redirected to a file or other destination that is typically not continuously monitored.

<br/>

**Public member functions:**<br/>
`static void exit(int status)`<br/>
Terminates the currently running application. The argument serves as a status code; by convention, a nonzero status code indicates abnormal termination.

<br/>

`static long currentTime()`<br/>
Returns the current time in milliseconds. Note that the value returned is the total number of milliseconds between the current time and midnight, January 1, 1970.

<br/>

`static void setIn(io::RInputStream s)`<br/>
Reassigns the "standard" input stream.

<br/>

`static void setOut(io::RPrintStream s)`<br/>
Reassigns the "standard" output stream.

<br/>

`static void setErr(io::RPrintStream s)`<br/>
Reassigns the "standard" error output stream.
