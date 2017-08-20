This page documents the most commonly asked questions when working with MWEngine

Note: The repository contents should always trigger a stable build. It is likely that there is a configuration issue with the local Android NDK installation (also see _README.md_ on build instructions).

### Cannot find Java classes in _nl.igorski.lib.audio.mwengine_

These files are under .gitignore, you must build these manually. See the _README.md_ file on how to build the native layer code. Once the native library has been built successfully, the libraries are available in both the _/libs_-folder and the _src/nl/igorski/lib/audio/mwengine_-folder.

### Crashes on app start / at runtime

If the application crashes when starting and there are no log messages coming from _AndroidRuntime_, it's a native crash. You can find the cause of the issue by using the following command:

    adb logcat | ndk-stack -sym obj/local/armeabi-v7a

where _armeabi-v7a_ can be replaced with the CPU architecture of the device/VM you are testing on. This command will relate the origin of the crash to the source code (giving you class name and line number).

If this fails you can do a logcat search for messages coming from "_mwengine_" (showing the native library name), this might show you something like:  

    W/System.err: mwengine native code library failed to load.
    W/System.err: java.lang.UnsatisfiedLinkError: dlopen failed: cannot locate symbol "__aeabi_memclr4" referenced by "/data/app/nl.igorski.example-2/lib/arm/libmwengine.so"...

where the above indicates that the device/VM that is being tested on has a lower version of Android than supported (for instance using _android-26_ as the NDK compile target will result in code not compatible on devices running OS versions lower than Android 8). Use the recommended version defined in _project.properties_ (currently the only use case for using _android-26_ (or higher) is to use AAudio as the driver).

### Filtering debug messages from MWEngine

The default _MWEngineActivity_ uses logtag "MWENGINE", this is also the same log tag as used in the library (see _global.h_). You can use the logcat filter "_D/MWENGINE_" to filter out the messages from the Java side of the application, and "_V/MWENGINE_" to filter out the messages from the native layer.