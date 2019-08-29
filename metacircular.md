# IoD metacircular implementation

In computing, a meta-circular evaluator (MCE) or meta-circular interpreter (MCI) is an interpreter which defines each feature of the interpreted language using a similar facility of the interpreter's host language. 
In terms of uniform data, we can speak about metacircular implementation as the IoD executable model implemented in itself.

This metacircular model can serve for multiple tasks:
* system internals learning for new users
* self-bootstrapping new versions from older ones
* integration testing for software development functionality

```py
## metacircular.py
# IoD metacircular implementation

from IoD import *

IoD = VM('IoD') ; print IoD
```
```
<IoD.VM instance at 0x7f469e30d200>
```
