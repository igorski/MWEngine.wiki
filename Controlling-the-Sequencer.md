As soon as the **AudioEngine**::_start()_-method has been invoked, the engine is ready _and continuously looking_ to render audio output. However, in most applications you will not need to extend the AudioEngine nor **Sequencer** to get your musical mayhem going (as en-queing and de-queing of **AudioEvents** is delegated to their respective **Instruments**, which have their own chapter inside the Wiki).

You will however need to exert control on what the Sequencer _should be doing_, which can be done using the **SequencerController**.

## **SequencerController**
_sequencercontroller.h_

When using the engine solely in C++, you can construct a new instance of SequencerController directly : 

```
SequencerController::SequencerController()
```

When using the engine through JNI in Java, you cannot construct a SequencerController directly as it is part of the initialization of the _nl.igorski.mwengine._**MWEngine**-class (see below).

### public methods

After construction you can [configure the engine](https://github.com/igorski/MWEngine/wiki/Configuration-and-initialization) :

    void prepare( int aBufferSize, int aSampleRate, float aQueuedTempo,
                  int aTimeSigBeatAmount, int aTimeSigBeatUnit )

Where _aBufferSize_ is the desired buffer size (will overwrite the _AudioEngineProps_ defined in _global.h_) and _aSampleRate_ is the desired sample rate (will overwrite the _AudioEngineProps_ defined in _global.h_). As optimal buffer sizes and sample rates differ per device, it is best to use this dynamic approach when initializing the engine (only invoke the _start()_-thread of the **AudioEngine** after this preparation routine).

_aQueuedTempo_ describes the tempo (in BPM) at which the sequence runs (for instance 120.0). _aTimeSigBeatAmount_ and _aTimeSigBeatUnit_ describe the time signature at which the sequence runs (beat amount describes the upper numeral in a time signature, for instance the "3" in 3/4, where as beat unit describes the lower numeral, i.e.: the "4" in 3/4).

    void setTempo( float aTempo, int aTimeSigBeatAmount, int aTimeSigBeatUnit )

Updates the tempo to given _aTempo_ (in BPM) and the time signature to given _aTimeSigBeatAmount_ / _aTimeSigBeatUnit_. Note this isn't executed _immediately_ but at the end of the current render cycle of the **AudioEngine** (and as such is theoretically delayed by the maximum of a a full buffer size). When adjusting the tempo in the Sequencer, the existing playback range values of all instantiated *AudioEvent*s are updated by the same ratio.

    setTempoNow( float aTempo, int aTimeSigBeatAmount, int aTimeSigBeatUnit )

The same as _setTempo()_ only applies the tempo update _immediately_. This should only be used when the engine isn't running or the **Sequencer** is paused to overcome reading from buffers that should be mutated to match the new sequence properties.

    float getTempo()

Returns the current tempo value of the engine.

    void setVolume( float aVolume )

Sets the master output volume to given _aVolume_ which should be a value between 0.0 to 1.0.

    void setPlaying( bool value )

Starts (_value_ true) or pauses (_value_ false) the **Sequencer**. When started, the queued **AudioEvent** s will be audible. when paused, the engine is _still running_ (which has the benefit that Processors can still operate, for instance: to keep repeating an echo buffer).

    void setLoopRange( int aStartPosition, int aEndPosition, int aStepsPerBar )

Defines the range of the sequence to play back. The sequencer will play everything between given _aStartPosition_ and given _aEndPosition_ and loop again from _aStartPosition_ indefinitely. _aStartPosition_ and _aEndPosition_ are specified as _buffer samples_ and _aStepsPerBar_ defines the subdivision of each measure (if this value differs from the current steps per bar, _updateStepsPerBar()_ is invoked). This method basically instructs the Sequencer which subset of the total "song" to play. The benefit of using _buffer samples_ instead of _measure numbers_ is that this enables you to loop between very specific subsets of a full measure (e.g. to loop between individual 16th notes, etc.).

Let's assume we are working at 120 BPM in 4/4 using a sample rate of 44.1 kHz, a single measure lasts 88200 samples (consult [this page](https://github.com/igorski/MWEngine/wiki/Timing-audio-%22events%22-in-a-musical-context) for the math). For this example we are working with 8 measures. The entire sequence then works in a range of _aStartPosition_ 0 (the start) up to _aEndPosition_ 705559 ((88200 * 8) - 1 ). If we wish to loop the _second measure_ the range would be _aStartPosition_ 88200 (start of the second measure) up to _aEndPosition_ 176399 (start of the second measure + a full measure length - 1). Note the subtractions of 1 as the sample indices start at 0.

    void updateStepsPerBar( int aStepsPerBar )

_aStepsPerBar_ describes the amount of subdivisions used for each individual measure. The steps are matched against the current time signature as this is used for the periodic notification of the engines position (see **Observer**). _aStepsPerBar_ can be any positive integer value, though it is suggested to keep this _musical_ (e.g. "16" to work in a 16-step sequencer context, or "64" to support 64th notes, etc.).

    void updateMeasures( int aValue, int aStepsPerBar )

Sets the amount of measures the current sequence should hold. _aValue_ is an integer value describing the amount of measures, while _aStepsPerBar_ describes the amount of subdivisions used for each individual measure, if this value differs from the current steps per bar, _updateStepsPerBar()_ is invoked.

Note this basically sets the total duration of the sequence, but leaves the currently looping range _unchanged_. In other words : if the Sequencer was looping a single measure, and _updateMeasures()_ has been invoked to reserve a total "song length" of four measures, the Sequencer will continue to loop the first measure.

    int getStepPosition()

Retrieves the current step position (smallest subdivision within a measure) of the Sequencer. If _updateStepsPerBar()_ has been invoked with a value of 16, this can be any value in the range of 0 to 15.

    int getBufferPosition()

Retrieves the current position in _samples_ of the engine. If the engine works at 120 BPM in 4/4 at a sample rate of 44.1 kHz, a single measure lasts 88200 samples. As such, the buffer position can be any value in the range of 0 to 88199.

    void setBufferPosition( int aValue )

Sets the current position in _samples_ of the engine to given integer _aValue_. This method will sanitize given value to remain within the minimum and maximum buffer position defined by the loop range.

    int getSamplesPerBeat()

Returns an integer value describing the amount of _samples_ needed for a single beat of the current sequence. If the engine works at 120 BPM in 4/4 at a sample rate of 44.1 kHz, there are 88200 samples in a single measure, and a single beat will hold ( 88200 / 4 beats ) == 22050 samples.

    int getSamplesPerStep()

Returns an integer value describing the amount of _samples_ needed for a single step of the current sequence. If the engine works at 120 BPM in 4/4 at a sample rate of 44.1 kHz, there are 88200 samples in a single measure. If the amount of steps per bar has been configured to hold 16 steps, a single beat will hold ( 88200 / 16 steps ) == 5512 samples.

    int getSamplesPerBar()

Returns an integer value describing the amount of _samples_ needed for a single bar/measure of the current sequence. If the engine works at 120 BPM in 4/4 at a sample rate of 44.1 kHz, there are 88200 samples within a single measure.

    int getTimeSigBeatAmount()

Returns the amount of beats of the current time signature. This is the upper numeral of the time signaturs (e.g. the "3" in 3/4)

    int getTimeSigBeatUnit()

Returns the amount of units of the current time signature. This is the lower numeral of the time signature (e.g. the "4" in 3/4)

    void rewind()

Sets the sequencers position to the start of the current range (as defined in _setLoopRange()_).

    void setNotificationMarker( int aPosition )

When the **Sequencer** 's "playback head" reaches given _aPosition_ a notification is broadcast over the Observers. You can use this method to receive a callback whenever the Sequencer has reached a "point of interest". You can set _aPosition_ to -1 to omit broadcasting notifications regarding marker positions.


    BulkCacher* getBulkCacher()

Retrieves the BulkCacher instance which can be used in conjunction with _cacheAudioEventsForMeasure()_ to pre-cache the **BaseCacheableAudioEvents** that should be audible in a next measure.

    void cacheAudioEventsForMeasure( int aMeasure )

Can be used to precache all instances of **BaseCacheableAudioEvent** that are present in given _aMeasure_ (number of the measure). This can be used to pre-render AudioEvents that have an expensive render-routine, ensuring that their contents are _ready for playback_ when the Sequencers playback position enters the given measure. Most applications don't require this, especially when working solely with **SampleEvents** or **BaseSynthEvents** that use a **WaveTable**.

## Using SequencerController in Java via nl.igorski.mwengine.MWEngine

This is _exactly the same_ as in the steps mentioned above, apart from the little fact mentioned in the [configuration of the engine](https://github.com/igorski/MWEngine/wiki/Configuration-and-initialization)-page, that the _nl.igorski.mwengine.**MWEngine**_-class acts as a wrapper for the **AudioEngine** and creates its own instance of **SequencerController**.

### public methods

```
void createOutput( int sampleRate, int bufferSize, int outputChannels, Drivers.types audioDriver );
```

Should be invoked prior to calling _start()_ (which starts the render thread to output audio). Given _sampleRate_ is the desired sample rate, where _bufferSize_ is the desired output buffer size. This method will create a new instance of SequencerController, making the engine ready for use

```
SequencerController getSequencerController()
```

Returns the **SequencerController**-instance wrapped inside the MWEngine.