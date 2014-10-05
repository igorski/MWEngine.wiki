This page looks into a practical example in sequencing sample based content using nothing but the MWEngine's core library. You can easily extend the core classes for creating your custom glitchy triggers, or to create an element of randomness (i.e. randomly choosing between different sample types to avoid a static sounding retrigger, for instance: different snares).

### SampleManager

All samples are to be loaded in the SampleManager and given a unique key. For instance : if you're to create a drum machine with alternate kick and snare patterns, you simply have one sample of each available inside the SampleManager. The AudioEvents that reference these samples simply point to the respective AudioBuffers inside the Samplemanager and thus consume no extra memory for each individual "drum hit".

You simply register a sample like so:

    SampleManager.setSample( "uniqueID", bufferSize, channelAmount, bufferLeft, bufferRight );

Where "uniqueID" is the unique identifier used to retrieve the sample from the SampleManager. _bufferSize_ indicates the size of the the samplebuffer, _channelAmount_ the amount of channels (i.e. "1" for mono, "2" for stereo), _bufferLeft_ and _bufferRight_ are _double*-lists containing the samples for both the left and right channel. If the sample is mono, you can null the value for _bufferRight_. The SampleManager will create a _AudioBuffer_ of the given arguments, which you can now retrieve by simply invoking : 

    AudioBuffer* sampleBuffer = SampleManager.getSample( "uniqueID" );

### SampleEvent

Is the base class for all AudioEvents which differs from the _BaseAudioEvent_ in that it supplies a method to set an AudioBuffer as the event's buffer, along with different methods to allow range-based playback (for instance to only play parts of the AudioBuffer in a loop, for auditioning, etc.).

Let's keep the drum machine example in mind and let's say we'd like to create a _SampleEvent_ that should sound the snare sample. We simply retrieve the snare sample from the SampleManager by using it's unique identifier and set is as the source for the SampleEvent, like so:

    SampleEvent snareEvent = new SampleEvent();
    snareEvent.setSample( SampleManager.getSample( "snare" ));

### Creating a sequenced sample based pattern

So how do we (quickly) get sequenced sound going ?

In order to play sequenced samples, you need a _SampleInstrument_. It is basically a class that will hold SampleEvents belonging to this sampler, and hold a unique _AudioChannel_ and _ProcessingChain_ (so the instrument has its own "mixer track"). Upon construction it will automatically be available to the sequencer and pushed into a Vector of sample playback instruments.

In this example we're going to assume you'll be making a single SampleInstrument, so it's index in the sequencers SampleInstrument-list will be 0.

Going back to the SampleEvent we created for the snare sound, we make it audible by adding it to this newly created SampleInstrument (which, as we previously stated, is present at index 0 in the sequencers instrument list):

     snareEvent.addToSequencer( 0 );

As we can play back multiple samples in the same instrument (and thus share its _AudioChannel_ and _ProcessingChain_) we'll add another SampleEvent to play a kick sound:

    SampleEvent kickEvent = new SampleEvent();
    kickEvent.setSample( SampleManager.getSample( "kick" ));
    kickEvent.addToSequencer( 0 );

If you would now start the sequencer (see example Activity in the Github repository), you should hear both the kick and snare on the first beat of the bar (note by setting "_setLoopable_" of a SampleEvent to true, it would keep repeating once it has finished playing a single buffer, essentially creating a "loop" that repeats regardless of sequencer position, ideal for drones, etc.).

To get something more musical going, let's enhance this example by timing the events : 

By default the engine sets the Sequencer tempo to 120 bpm and the default amount of measures/bars is set at 1. If your devices' preferred sample rate is at 44100 Hz, this would mean a single buffer is 88200 samples long (a single measure at 120 bpm lasts 2 seconds). Let's create a terribly interesting "rhythm" by having the snare play on the second beat of the bar (instead of simultaneously with the kick) on the first. Simply set the Event position like this:

    snareEvent.setSampleStart( 22050 );
    snareEvent.setSampleEnd( snareEvent.getSampleStart() + snareEvent.getSampleLength() );

22050 samples is the offset of the second beat in 120 bpm bar at 44.1 kHz. We update the sample end position (after which the sample is "cut off" and won't continue playing) by adding the sampleLength to the new sampleStart offset. That's it.

Note you can change AudioEvent-offsets while playing as the _Sequencer_ is responsible for feeding appropriate events at the given playback position to the engine.

For these above calculations you can use the _BufferUtility_ which translates the concept of time and musical paradigms to buffer samples.

### How about a practical (musical) example ?

Will do. Please continue to : [creating a simple drum machine](https://github.com/igorski/MWEngine/wiki/Example-:-Creating-a-simple-drum-machine).