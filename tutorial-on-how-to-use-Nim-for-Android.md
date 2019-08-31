# tutorial on how to use Nim for Android

* https://forum.nim-lang.org/t/5152
* https://forum.nim-lang.org/t/2670

### About


## What's next after creating demo C++ NDK project?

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

