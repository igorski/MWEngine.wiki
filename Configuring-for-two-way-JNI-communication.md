The application build files have been written to be compiled using [SWIG](http://www.swig.org), allowing the C++ code to be wrapped for use in Java, using JNI (Java Native Interface).

Use of JNI gives the benefit that the audio engines modules can be invoked and manipulated from a Java application, while still being executed in a native layer outside of the Java VM for optimum performance. Using SWIG allows the audio engines source to be written in pure C++ according to the familiar guidelines, without having to write code explicitly for use with Java, it is up to SWIG to provide the wrappers. This has the benefit that MWEngine can be used solely within the context of a C(++) application.

## Two-way communication

It's important to know that you can write a perfectly fine audio application without having to worry about receiving information from the native layer. For instance, you merely want to create modules and adjust their properties. Using SWIG all modules are available as either constructable objects or static classes. For instance you could start the engine like so:

     NativeAudioRenderer engine = new NativeAudioRenderer( getApplicationContext() );
     engine.createOutput( 44100, 512 );
     engine.updateMeasures( 1 ); // we'll loop just a single measure
     engine.start();

And quickly create an environment like so:

    SynthInstrument synthesizer = new SynthInstrument();
    synthesizer.setWaveform( 2 );
    synthesizer.getProcessingChain().addProcessor( new Delay( 250f, 2000f, .35f, .5f, 1 ));

...continuing to add AudioEvents, start the sequencer, etc. etc.

It is however desirable that you can also receive messages from the engine from the native layer (for instance: to follow changes in the sequencers playback position so you can change the state of a progress bar, to create custom notifications, etc.). MWEngine can do this task using the *JavaBridge*. The engine contains some default messages that are broadcast (on step position update, a change in recording status, to request an error callback on initialization failure, etc.) to the static *Observer*-class. If you choose to use JNI in your build, this class already has some default methods that broadcast messages via JNI onto the a Java class that acts as a mediator between the Java layer and the native layer.

So onto:

## Configuring the build for different scenarios

h3. Scenario 1. "So I can run high performance native code with Java ? Yes please!"

Excellent. To ensure the *JavaBridge* is available, make sure the following compiler directive is present in _global.h_ :

    #define USE_JNI

This will add some JNI specific operations to the AudioEngine and the Observer so it automatically broadcasts the default set of messages (to the *NativeAudioRenderer* Java class, which is a standard part of the MWEngine library and defined in _javabridge.h_ as the mediating class).

However, you must make sure that _mwengine.i_ (the descriptor file that tells SWIG which native classes to make available to JNI) contains the following include:

    #include "javabridge_api.h"
    %include "javabridge_api.h"

which is a header file that contains methods to manipulate the AudioEngine's thread via proxy (the reason for this is that the proxied method allows us to grab a reference to the Java VM (and the calling Java object, which by default is the mediating class *NativeAudioRenderer*) prior to starting the method of the same name in the AudioEngine. This allows us to update the reference to the Java environment to overcome concurrency errors when the Java environment is threading.

The other additional step is to add the following file into the makefile _Android.mk_ :

    javabridge.cpp \

which ensures the **JavaBridge** is part of the compiled library. Note that by not adding the _javabridge.h_ file to the _mwengine.i_-file the JavaBridge is not accessible from Java (and it shouldn't!). The Java side merely needs to ensure that it has public (static) methods available for the native layer to call (and that these are mapped in _javabridge.h_). 

h5. ProGuard

When obfuscating and minimizing the Java code for a production build, keep in mind that the methods callable from the native layer should NOT be removed NOR renamed. The _javabridge.h_ requires a specific signature for the Java side of things, otherwise communications will fail (!).

h3. Scenario 2. "I will be using the MWEngine solely from C++"

And why not? In _global.h_ simply make sure **USE_JNI** isn't defined and update the build shell script to omit using SWIG for a pure native library.