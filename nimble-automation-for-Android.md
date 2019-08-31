### nimble automation for Android

To develop for Android NDK we need some custom command in `droid.nimble`:

```nimble
### droid.nimble
# Build automation

import os

task droid, "generate source code for Android SDK project":
  echo("Hello World!")
```


