# tutorial on how to use Nim for Android

* https://forum.nim-lang.org/t/5152
* https://forum.nim-lang.org/t/2670
* https://github.com/yglukhov/nimx
* https://github.com/OnsetGame/falcon

### About

What we want here? I'm going to write a **tutorial on using Nim in Android development**, by making some lite [[object message passing virtual machine]] with [[FORTH]]-like command-line interface.

Why it is important? Nim is a very perspective programming language targets on embedded development, and in generic programming in place of Python and C++. Yes, it can beat C++ due to its metaprogramming facilities, and using C(++) code generation (*) for second stage _compilation_. Due to C(++) _translation_ Nim is able to integrate with any software environment using any C (cross-)compiler does not matter what platform you want to try.

(*) I'm importunately want to call it **translation** but not compilation as it mostly called now.

## What's next after creating demo C++ NDK project?

First, I created NDK project in `~/IoD/droid` directory using Studio C++ Project wizard.

### Check all toolchain is ready for work

* Nim part
```sh
ponyatov@debian:~$ which nim
/home/ponyatov/.nimble/bin/nim
```
```sh
ponyatov@debian:~$ which nimble
/home/ponyatov/.nimble/bin/nimble
```
```sh
ponyatov@debian:~$ nim -version
Nim Compiler Version 0.20.2 [Linux: amd64]
Compiled at 2019-07-17
Copyright (c) 2006-2019 by Andreas Rumpf

git hash: 88a0edba4b1a3d535b54336fd589746add54e937
active boot switches: -d:release
```
```sh
ponyatov@debian:~$ nimble -v
nimble v0.10.2 compiled at 2019-08-24 18:09:47
git hash: d7c637c6bcd9a2f306d1126edb9d242f7e316db0
```

* Android NDK part

```sh
ponyatov@debian:~$ which adb
/home/ponyatov/Android/Sdk/platform-tools//adb
ponyatov@debian:~$ adb devices
List of devices attached
DUTK6TYS5PZ9MNQC        device
```
```sh
ponyatov@debian:~$ which cmake
/home/ponyatov/Android/Sdk/cmake/3.10.2.4988404/bin/cmake
```

