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

### Create nimble project:
```
ponyatov@debian:~/IoD$ ls droid/
app  build.gradle  gradle  gradle.properties  gradlew  gradlew.bat  IoD.iml  local.properties  settings.gradle
ponyatov@debian:~/IoD$ nimble create droid
  Executing task create in /home/ponyatov/IoD/IoD.nimble
     Error: Could not find task create in /home/ponyatov/IoD/IoD.nimble
      Hint: Run `nimble --help` and/or `nimble tasks` for a list of possible commands.
ponyatov@debian:~/IoD$ nimble init droid
      Info: Package initialisation requires info which could not be inferred.
        ... Default values are shown in square brackets, press
        ... enter to use them.
      Using "droid" for new package name
      Using "Dmitry Ponyatov" for new package author
      Using "src" for new package source directory
    Prompt: Package type?
        ... Library - provides functionality for other packages.
        ... Binary  - produces an executable for the end-user.
        ... Hybrid  - combination of library and binary
        ... For more information see https://goo.gl/cm2RX5
     Select Cycle with 'Tab', 'Enter' when done
    Answer: hybrid
    Prompt: Initial version of package? [0.1.0]
    Answer: 0.0.1
    Prompt: Package description? [A new awesome nimble package]
    Answer: IoD implementation for Android NDK
    Prompt: Package License?
        ... This should ideally be a valid SPDX identifier. See https://spdx.org/licenses/.
     Select Cycle with 'Tab', 'Enter' when done
    Answer: MIT
    Prompt: Package Backend?
        ... c    - Compile using C backend.
        ... cpp  - Compile using C++ backend.
        ... objc - Compile using Objective-C backend.
        ... js   - Compile using JavaScript backend.
     Select Cycle with 'Tab', 'Enter' when done
    Answer: cpp
    Prompt: Lowest supported Nim version? [0.20.2]
    Answer: 
   Success: Package droid created successfully
```

https://github.com/ponyatov/IoD/blob/a7ba7342a1b7a36abb9bfafc94fd0a5cf2e51d63/droid/droid.nimble

Next, go to [nimx](https://github.com/yglukhov/nimx) and [falcon](https://github.com/OnsetGame/falcon) projects trying to steal some hints on NDK-bound build:

```nimble
# droid.nimble
backend       = "cpp"
# Dependencies
requires "https://github.com/yglukhov/android"
```

External dependencies for the project must be installed:
```
ponyatov@debian:~/IoD/droid$ nimble install
  Verifying dependencies for droid@0.0.1
 Installing https://github.com/yglukhov/android@any version
Downloading https://github.com/yglukhov/android using git
  Verifying dependencies for android@0.1.0
 Installing jnim@any version
Downloading https://github.com/yglukhov/jnim using git
  Verifying dependencies for jnim@0.5.0
 Installing jnim@0.5.0
   Success: jnim installed successfully.
 Installing android@0.1.0
   Success: android installed successfully.
 Installing droid@0.0.1
   Building droid/droid using cpp backend
   Success: droid installed successfully.
```

### Some Android project tunes

#### Application logo

I took only 64x64 free logo, and removed hi-res

```
ponyatov@debian:~/IoD$ find droid/app/src/main/res/mipmap*/
droid/app/src/main/res/mipmap-mdpi/
droid/app/src/main/res/mipmap-mdpi/triangle.png
```
![](triangle.png)

`droid/app/src/main/AndroidManifest.xml`
```
    <application
        android:icon="@mipmap/triangle"
        <!--        android:roundIcon="@mipmap/ic_launcher_round"-->
```

```