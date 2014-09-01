This page looks into a practical example in sequencing sample based content using nothing but the MWEngine's core library. You can easily extend the core classes for creating your custom glitchy triggers, or to create an element of randomness (i.e. randomly choosing between different sample types to avoid a static sounding retrigger, for instance: different snares).

The examples are written using C++ syntax, however if you wish to use these classes using JNI, simply exchange all pointer operators (such as the _->_'s with dots, and remove the _*_'s ;-) )

### SampleManager

All samples are to be loaded in the SampleManager and given a unique key. For instance : if you're to create a drum machine with alternate kick and snare patterns, you simply have one sample of each available inside the SampleManager. The AudioEvents that reference these samples simply point to the respective AudioBuffers inside the Samplemanager and thus consume no extra memory for each individual "drum hit".

You simply register a sample like so:

    SampleManager.setSample( "uniqueID", bufferSize, channelAmount, bufferLeft, bufferRight );

Where "uniqueID" is the unique identifier used to retrieve the sample from the SampleManager. _bufferSize_ indicates the size of the the samplebuffer, _channelAmount_ the amount of channels (i.e. "1" for mono, "2" for stereo), _bufferLeft_ and _bufferRight_ are _double*-lists containing the samples for both the left and right channel. If the sample is mono, you can null the value for _bufferRight_. The SampleManager will create a _AudioBuffer_ of the given arguments, which you can now retrieve by simply invoking : 

    AudioBuffer* sampleBuffer = SampleManager.getSample( "uniqueID" );

### SampleEvent

Is the base class for all AudioEvents which differs from the _BaseAudioEvent_ in that it supplies a method to set an AudioBuffer as the event's buffer, along with different methods to allow range-based playback (for instance to only play parts of the AudioBuffer in a loop, for auditioning, etc.).

Let's keep the drum machine example in mind and let's say we'd like to create a _SampleEvent_ that should sound the snare sample. We simply retrieve the snare sample from the SampleManager by using it's unique identifier and set is as the source for the SampleEvent, like so:

    SampleEvent* snareEvent = new SampleEvent();
    snareEvent->setSample( SampleManager->getSample( "snare" ));

### Creating a sequenced sample based pattern

TODO : write up on this ;)