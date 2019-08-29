# Frame class

All data inherited from the base uniform [[Frame]] class, implements [[uniform interface]] for data (knowledge) representation.

```py
class Frame:
    def __init__(self,V):
        # type/class tag (required for PLY parser library)
        self.type = self.__class__.__name__.lower()
        # scalar value
        self.val  = V
        # slots = attributes = string-keyed associative array
        self.slot = {}
        # nested elements = vector = stack = queue
        self.nest = []
```
* **type** field indicated every object type in runtime. Not all languages has an ability to track object classes (C++), so this field is required to be implemented obviously as data field for portability. Many languages has predefined word `type` so it should be renamed to `typ` (in Python we don't renamed it to be compatible with [[PLY]] parser library).
* **val** scalar value for any primitive _data type of implementation language_, the text [[String]] is mostly universal data type

The pair of `<type:value>` or `<T:V>` in short is the simplest text form to identify and represent any data object. While strings is the most universal data type can represent anything, we also need to know the type to distinct multiple semantics different for [[String]], [[Symbol]], and textual representation of [[Number]]s.

* **slot** holds other objects indexed by names
* **nest** required for any ordered storage

