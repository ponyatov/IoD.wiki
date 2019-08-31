# FORTH language

## Ugly programming language, but the best ever command shell.

FORTH also can be treated as the simplest programming platform as it can can be. It has three fundamental things:
* memory to store data and programs
* stack to hold data between operations
* vocabulary to run executable entities by its name

That's all the language. FORTH is no-syntax language. When you send a command string to the interpreter, it 
* sequentially selects groups of non-space characters from the beginning of code stream
* treat every group called **word** as the name of an executable element in vocabulary, and
* run found executable chunk.

Factically, there are no any special control and definition structures in a language. All standard FORTH words which do flow control in a program, just the same words as words you define yourself.

Due to shared stack usage, you write programs using [concatenative programming paradigm](https://en.wikipedia.org/wiki/Concatenative_programming_language): you define new executable words by using existing ones.

### Links to dive

* https://www.forth.com/starting-forth/
