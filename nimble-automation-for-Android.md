### nimble automation for Android

To develop for Android NDK we need some custom command in `droid.nimble`:

```nimble
### droid.nimble
# Build automation

import os

task droid, "generate source code for Android SDK project":
  echo("Hello World!")
```

When you run `nimble droid` from the command line, a lot of complex things can be done automatically, you can write a very complex building system using [nimscript](https://nim-lang.org/docs/nims.html). The most important thing we must is Nim compiler configuring before build:
```nimble
# Build automation

const home = getEnv("HOME")
const cwd  = getCurrentDir()
const cpp  = cwd & "/app/src/main/cpp" # project /cpp

# const nimbase = "https://raw.githubusercontent.com/nim-lang/csources/master/c_code/nimbase.h"
const nimbase = home & "/.choosenim/toolchains/nim-" & NimVersion & "/c_code/nimbase.h"

task droid, "generate source code for Android SDK project":
    # configure compiler for code generation
    switch("os","android")    # target os
    switch("cpu","arm")       # most mobiles has ARM
    # switch("t","-m32")
    # switch("l","-m32")
    switch("compileOnly")     # don't run compiler, _translation_ only
    switch("noMain")
    switch("nimcache",cpp)    # add files to app /cpp
    # # prepare .h files
    const h = cpp & "/nimbase.h"
    if not existsFile(h): discard
    writeFile h,"#include " & '"' & nimbase & '"'
    # switch to next nimble command
    setCommand "build"
```
After you run `nimble droid` you'll get translated .cpp files in your Android Studio project, but they will not be included in build:
```
ponyatov@debian:~/IoD/droid$ nimble droid
  Executing task droid in /home/ponyatov/IoD/droid/droid.nimble
  Verifying dependencies for droid@0.0.1
      Info: Dependency on https://github.com/yglukhov/android@any version already satisfied
  Verifying dependencies for android@0.1.0
      Info: Dependency on jnim@any version already satisfied
  Verifying dependencies for jnim@0.5.0
   Building droid/droid using cpp backend
```
```
ponyatov@debian:~/IoD/droid$ ls -la app/src/main/cpp/
-rw-r--r-- 1 ponyatov ponyatov   1702 Aug 31 09:36 CMakeLists.txt
-rw-r--r-- 1 ponyatov ponyatov   1823 Aug 31 17:41 droid.json
-rw-r--r-- 1 ponyatov ponyatov   4379 Aug 31 17:41 droid.nim.cpp
-rw-r--r-- 1 ponyatov ponyatov   2636 Aug 31 17:41 droidpkg7submodule.nim.cpp
-rw-r--r-- 1 ponyatov ponyatov    269 Aug 31 09:36 native-lib.cpp
-rw-r--r-- 1 ponyatov ponyatov   4463 Aug 31 17:41 stdlib_io.nim.cpp
-rw-r--r-- 1 ponyatov ponyatov 228139 Aug 31 17:41 stdlib_system.nim.cpp
```

Also, we should include generated files in `.gitignore`. It is not needed if you want to provide generated source on GitHub, so anybody can build your project without Nim install.
```gitignore
# .gitignore
*.json
*.nim.cpp
nimbase.h
```