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

const cwd = getCurrentDir()

task droid, "generate source code for Android SDK project":
    # configure compiler for code generation
    switch("os","android")                          # target os
    switch("cpu","arm")                             # most mobiles has ARM
    switch("compileOnly")                           # don't run compiler, _translation_ only
    switch("nimcache",cwd & "/app/src/main/cpp")    # add files to app /cpp
    # switch to next nimble command
    setCommand "build"
```
