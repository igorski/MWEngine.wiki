If you wish to use MWEngine from Java, you can benefit from the static JavaUtilities class that is provided inside the jni/jni-folder.

### Creating AudioBuffers from audio samples and storing them inside the SampleManager

What you need is an array of double precision floating point values holding the sample data. One array per audio channel that is (so two lists for stereo). Let's assume you have stored these in a variable:

    double[][] sampleBuffers;

If you have a mono sample you can use :

    JavaUtilities.createSampleFromBuffer( "foo", sampleBuffers[0].length, sampleBuffers.length, sampleBuffers[ 0 ], null );

If you have a stereo sample you can use:

    JavaUtilities.createSampleFromBuffer( "foo", sampleBuffers[0].length, sampleBuffers.length, sampleBuffers[ 0 ], sampleBuffers[ 1 ] );

(more channels are currently unsupported for this utility).

What happens here is that the sampleBuffers content are stored inside the static SampleManager class under the key "foo". Note that at this point the sample data is also stored in memory on the native side, you can now dispose the reference to sampleBuffers safely in Java to prevent using too much memory.

You can now continue the instructions as described in the Wiki. So for instance, to create a new SampleEvent to play back the sample "foo" we just stored in the SampleManager :

    SampleEvent fooEvent = new SampleEvent( sampledInstrumentReference );
    fooEvent.setSample( SampleManager.getSample( "foo" ));