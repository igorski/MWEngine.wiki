As soon as the **AudioEngine**::_start()_-method has been invoked, the engine is ready _and continuously looking_ to render audio output. However, in most applications you will not need to extend the AudioEngine nor **Sequencer** to get your musical mayhem going (as en-queing and de-queing of **AudioEvents** is delegated to their respective **Instruments**, which have their own chapter inside the Wiki).

You will however need to exert control on what the Sequencer _should be doing_, which can be done using one of the following methods: 

## From C++ using SequencerAPI

The **AudioEngine** and **Sequencer** provide static / global methods that are shared among the actors of the MWEngine. To send directives regarding the sequence / loop state, you must construct a new instance of **SequencerAPI** : 

    SequencerAPI::SequencerAPI()

### public methods

After construction you can [configure the engine](https://github.com/igorski/MWEngine/wiki/Configuration-and-initialization) :

    void prepare( int aBufferSize, int aSampleRate, float aQueuedTempo,
                  int aTimeSigBeatAmount, int aTimeSigBeatUnit )

Where _aBufferSize_ is the desired buffer size (will overwrite the _AudioEngineProps_ defined in _global.h_) and _aSampleRate_ is the desired sample rate (will overwrite the _AudioEngineProps_ defined in _global.h_). As optimal buffer sizes and sample rates differ per device, it is best to use this dynamic approach when initializing the engine (only invoke the _start()_-thread of the **AudioEngine** after this preparation routine).

_aQueuedTempo_ describes the tempo (in BPM) at which the sequence runs (for instance 120.0). _aTimeSigBeatAmount_ and _aTimeSigBeatUnit_ describe the time signature at which the sequence runs (beat amount describes the upper numeral in a time signature, for instance the "3" in 3/4, where as beat unit describes the lower numeral, i.e.: the "4" in 3/4).

    void updateMeasures( int aValue, int aStepsPerBar )

Sets the amount of measures the current sequence should hold. _aValue_ is an integer value describing the amount of measures, while _aStepsPerBar_ describes the amount of subdivisions used for each individual measure (this is used for the period notification of the engines position (see **Observer**) and can be any integer value, though it is suggested to keep this _musical_ (e.g. "16" to work in a 16-step sequencer context, or "64" to support 64th notes, etc.)

    void setLoopPoint( int aStartPosition, int aEndPosition, int aStepsPerBar )

Defines the range of the sequence in _buffer samples_, as well as the subdivision of each unique measure, defined in _aStepsPerBar_.

Let's assume we are working at 120 BPM in 4/4 using a sample rate of 44.1 kHz, a single measure lasts 88200 samples. For this example we are working with 8 measures. The entire sequence then works in a range of _aStartPosition_ 0 (the start) up to _aEndPosition_ 705600 (88200 * 8). If we wish to loop the _second measure_ the range would be _aStartPosition_ 88200 (start of the second measure) up to _aEndPosition_ 176400 (start of the second measure + a full measure length).

    void setTempo( float aTempo, int aTimeSigBeatAmount, int aTimeSigBeatUnit )

Updates the tempo to given _aTempo_ (in BPM) and the time signature to given _aTimeSigBeatAmount_ / _aTimeSigBeatUnit_. Note this isn't executed _immediately_ but at the end of the current render cycle of the **AudioEngine** (and as such is theoretically delayed by the maximum of a a full buffer size).

    setTempoNow( float aTempo, int aTimeSigBeatAmount, int aTimeSigBeatUnit )

The same as _setTempo()_ only applies the tempo update _immediately_. This should only be used when the engine isn't running or the **Sequencer** is paused to overcome reading from buffers that should be mutated to match the new sequence properties.

    void setPlaying( bool value )

Starts (_value_ true) or pauses (_value_ false) the **Sequencer**. When started, the queued **AudioEvent** s will be audible. when paused, the engine is _still running_ (which has the benefit that Processors can still operate, for instance: to keep repeating an echo buffer).

    void rewind()

Sets the sequencers position to the start of the current range (as defined in _setLoopPoint()_).

    void setVolume( float aVolume )

Sets the master output volume to given _aVolume_ which should be a value between 0.0 to 1.0.

    BulkCacher* getBulkCacher()

Retrieves the BulkCacher instance which can be used in conjunction with _cacheAudioEventsForMeasure()_ to pre-cache the **BaseCacheableAudioEvents** that should be audible in a next measure.

    void cacheAudioEventsForMeasure( int aMeasure )

Can be used to precache all instances of **BaseCacheableAudioEvent** that are present in given _aMeasure_ (number of the measure). This can be used to pre-render AudioEvents that have an expensive render-routine, ensuring that their contents are _ready for playback_ when the Sequencers playback position enters the given measure. Most applications don't require this, especially when working solely with **SampleEvents** or **BaseSynthEvents** that use a **WaveTable**.

## From Java using NativeAudioRenderer

As mentioned in the [configuration of the engine](https://github.com/igorski/MWEngine/wiki/Configuration-and-initialization)-page, the _nl.igorski.lib.audio.renderer.**NativeAudioRenderer**_-class acts as a wrapper for both the **AudioEngine** and the **SequencerAPI**, as such when working solely from Java, you can operate the engines properties as well as the Sequencers environment from solely this class.

### public methods

    void createOutput( int aSampleRate, int aBufferSize )

Should be invoked prior to calling _start()_ (which starts the render thread to output audio). Given _aSampleRate_ is the desired sample rate, where _aBufferSize_ is the desired output buffer size.

    void updateMeasures( int aValue )

Defines the amount of measures the sequence will occupy (minimum allowed value is 1 for a sequence lasting a single measure). This should be invoked prior to starting the render thread using _start()_.

    void setLoopPoint( int aStartPosition, int aEndPosition )

Defines the range of the sequence in _buffer samples_.

Let's assume we are working at 120 BPM in 4/4 using a sample rate of 44.1 kHz, a single measure lasts 88200 samples. For this example we are working with 8 measures. The entire sequence then works in a range of _aStartPosition_ 0 (the start) up to _aEndPosition_ 705600 (88200 * 8). If we wish to loop the _second measure_ the range would be _aStartPosition_ 88200 (start of the second measure) up to _aEndPosition_ 176400 (start of the second measure + a full measure length).

    void setPlaying( boolean value )

Starts (_value_ is true) or pauses (_value_ is false) the Sequencer. NOTE : the public methods _pause()_, _unpause()_ and _isPaused()_ relate to the _thread_ state (the render loop), NOT the Sequencer state.

    void setTempo( float aTempo, int aTimeSigBeatAmount, int aTimeSigBeatUnit )

Updates the tempo to given _aTempo_ (in BPM) and the time signature to given _aTimeSigBeatAmount_ / _aTimeSigBeatUnit_. Note this isn't executed _immediately_ but at the end of the current render cycle of the **AudioEngine** (and as such is theoretically delayed by the maximum of a a full buffer size). 

_aTimeSigBeatAmount_ and _aTimeSigBeatUnit_ describe the time signature at which the sequence runs (beat amount describes the upper numeral in a time signature, for instance the "3" in 3/4, where as beat unit describes the lower numeral, i.e.: the "4" in 3/4).

    void setTempoNow( float aTempo, int aTimeSigBeatAmount, int aTimeSigBeatUnit )

The same as _setTempo()_ only applies the tempo update _immediately_. This should only be used when the engine isn't running or the **Sequencer** is paused to overcome reading from buffers that should be mutated to match the new sequence properties.

    void rewind()

Rewinds the Sequencer to the start of the current range defined using _ setLoopPoint()_.

    float getVolume()
    void setVolume( float aVolume )

Getters and setters for the master output volume, valid values are within the 0.0 to 1.0 range.

    int getPosition()

Returns the current _step position_ of the **Sequencer**. Note that this is _not_ a buffer sample index, but a subdivision index. E.g. if we're running in a 16 step sequencer context, this value is 0 - 15 to determine at which 16th need the sequencer is currently at.

    SequencerAPI getAPI()

Returns the **SequencerAPI** instance wrapped inside the NativeAudioRenderer.