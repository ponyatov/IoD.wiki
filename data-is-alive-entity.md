**To compute some subclass of data must be executable** in some [[execution context]] provided by the IoD virtual machine and execution environment where it runs (host OS, hardware, networking infrastructure, implementation language runtime and libraries).

* Any and every data is executable.
* [[Primitive]] unattributed objects compute to itself while executing.
* Data [[Container]]s can behave differently depending on the use context.\
As an example, [[Vector]] can be computed to a new vector has the same size and structure by executing every of its element. Contrary, the same Vector can be executed by list computation in Lisp model semantics, where the first element treated as a function gots the rest of list as argument(s), and computation result is a returned data.
* [[Active]] objects targeted especially for computation description, and represents the computation process itself
  * [[VM]] object 
    * represents a single computing node in a system, 
    * acts as execution context encapsulated in a single object, and at the same time 
    * act as the simplest stack-oriented programming language can ever be done.