This page documents the most commonly asked questions when working with MWEngine

Note: The repository contents should _always_ trigger a stable build. First ensure you have followed all the steps in the _README.md_ file with regards to dependencies and configuration.

### Cannot find Java classes in _nl.igorski.mwengine.core_

This implies that the native layer code has not been built or that SWIG wrapping has failed. The contents of this folder are under .gitignore and should always be generated.

There is a known issue where after successfully building the native layer code, Android Studio does not recognize the generated files as classes (note that builds and deployments should work at this point). Simply close and reopen the project window and all should be fine. If that should _still_ fail, navigate to the _/java/nl/igorski/mwengine/core/_-folder in the Project panel, right click the folder and _Unmark this directory as sources root_ using the _Mark directory as_ submenu.

### Crashes on app start / at runtime

If the application crashes when starting and there are no log messages coming from _AndroidRuntime_, it's a native crash. You can find the cause of the issue by using the following command:

```
adb logcat | ndk-stack -sym obj/local/{ARCHITECTURE}
```

where _{ARCHITECTURE}_ can be replaced with the CPU architecture of the device/VM you are testing on. This command will relate the origin of the crash to the source code (giving you class name and line number).

If this fails you can do a logcat search for messages coming from "_mwengine_" (showing the native library name), this might show you something like:  

```
W/System.err: mwengine native code library failed to load.
W/System.err: java.lang.UnsatisfiedLinkError: dlopen failed: cannot locate symbol "__aeabi_memclr4" referenced by "/data/app/nl.igorski.example-2/lib/arm/libmwengine.so"...
```

where the above indicates that the device/VM that is being tested on has a lower version of Android than supported (for instance using _android-26_ as the NDK compile target will result in code not compatible on devices running OS versions lower than Android 8).

### Filtering debug messages from MWEngine

The default _MWEngineActivity_ uses logtag "MWENGINE", this is also the same log tag as used in the library (see _global.h_). You can use the logcat filter "_D/MWENGINE_" to filter out the messages from the Java side of the application, and "_V/MWENGINE_" to filter out the messages from the native layer.