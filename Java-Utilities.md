If you wish to use MWEngine from Java, you can benefit from the static JavaUtilities class that is provided inside the _jni/jni_-folder.

### Using JavaUtilities inside your project

Ensure that inside the makefile _Android.mk_ you include:

    jni/javautilities.cpp \

to ensure it is part of the compiled library.

Inside the SWIG interface file _mwengine.i_ be sure to add:

    #include "jni/javautilities.h"
    %include "jni/javautilities.h"

to ensure that the static JavaUtilities-class is exposed to the Java-layer.

### Creating AudioBuffers from audio samples and storing them inside the SampleManager

The **AudioBuffer**-class is not exposed to Java as it is a core actor of the engine and is indirectly created/referenced by **AudioEvents** instead...

...which is kinda annoying if you want to use samples loaded directly from your Java application. To overcome this, you can use the following wrapper function:

    JavaUtilities.createSampleFromBuffer( String sampleId, int bufferSize, int amountOfChannels,
                                          double[] leftBuffer, double[] optRightBuffer );

which will create an AudioBuffer holding _amountOfChannels_ amount of channels each at _bufferSize_ in length and register it inside the SampleManager under the given key _sampleId_.

The _leftBuffer_ and _optRightBuffer_ values are arrays holding the sample data. There are plenty of Java libraries available that allow you to read sample data from .MP3-, .WAV-, .OGG-files, etc. which we will not document here. We'll assume that at this point you have access to the raw uncompressed sample data of a file, and that the samples are of a double precision floating point-type.

If we assume the sample data is stored inside this variable:

    double[][] sampleBuffers;

...where the first dimension holds the channels (two for a stereo buffer) and the second dimension contains all the samples in a channel (note the amount of samples should be of equal length for all channels), we can then register a stereo sample under the name "foo" like this : 

    JavaUtilities.createSampleFromBuffer( "foo", sampleBuffers[0].length, sampleBuffers.length,
                                          sampleBuffers[0], sampleBuffers[1] );

and register a mono sample under the name "bar" like this:

    JavaUtilities.createSampleFromBuffer( "bar", sampleBuffers[0].length, sampleBuffers.length,
                                          sampleBuffers[0], null );

(more channels are currently unsupported for this utility).

To now use this AudioBuffer/sample inside your application you can follow the [example on working with sample based content](https://github.com/igorski/MWEngine/wiki/Example-:-working-with-sample-based-content).

but basically, to create a new SampleEvent to play back the sample "foo" from the SampleManager :

    SampleEvent fooEvent = new SampleEvent( sampledInstrumentReference );
    fooEvent.setSample( SampleManager.getSample( "foo" ));