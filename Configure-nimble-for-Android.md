## Configure nimble for Android

Next, go to [nimx](https://github.com/yglukhov/nimx) and [falcon](https://github.com/OnsetGame/falcon) projects trying to steal some hints on NDK-bound build:

```nimble
# droid.nimble
backend       = "cpp"
# Dependencies
requires "https://github.com/yglukhov/android"
```

External dependencies for the project will be installed on build:
```
ponyatov@debian:~/IoD/droid$ nimble build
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
   Building droid/droid using cpp backend
```

### [[nimble automation for Android]]
