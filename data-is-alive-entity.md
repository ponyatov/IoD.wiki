**To compute some subclass of data must be executable** in some [[execution context]] provided by the IoD virtual machine and execution environment where it runs (host OS, hardware, networking infrastructure, implementation language runtime and libraries).

* **Any and every data is executable** for [[uniformity|uniform interface]].
* [[Primitive]] unattributed objects compute to itself while executing.
```py
class Primitive(Frame):
    def eval(self,ctx): ctx // self

class String(Primitive): pass
class Symbol(Primitive): pass
class Number(Primitive): pass
```
* Data [[Container]]s can behave differently depending on the use context.\
As an example, [[Vector]] can be computed to a new vector has the same size and structure by executing every of its element. Contrary, the same Vector can be executed by list computation in Lisp model 
semantics, where the first element treated as a function gots the rest of list as argument(s), and computation result is a returned data.
```py
class Container(Frame): pass

class Vector(Container): pass
class Stack(Container): pass
class Dict(Container): pass
class Queue(Container): pass
```
* [[Active]] objects targeted especially for computation description, and represents the execution process itself
  * [[VM]] object 
    * represents a single computing node in a system, 
    * acts as execution context encapsulated in a single object, and at the same time 
    * act as the simplest stack-oriented programming language can ever be done.
  * [[Cmd]] represents single data machine operation -- what is it do, and what commands you want to have, is your own decision
  * [[Seq]]uence represents the classical **seq**uential program, all operations will be done one by one without reordering, they can be nested and recursive.
```py
class Active(Frame): pass
    
class VM(Active): pass
class Cmd(Active): pass
class Seq(Active,Vector): pass
```
* [[Meta]] represents metadata: the data about data -- classes and types, software system components, configuration, database schemes,..
