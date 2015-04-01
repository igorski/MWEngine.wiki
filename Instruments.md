An Instrument is basically a convenient wrapping object which provides you with a unique **AudioChannel** (a "channel strip" on the mixer) and an interface to add **AudioEvents** to the Sequencer. Additionally, the AudioChannel provides the instrument with a unique **ProcessingChain** which can apply DSP effects solely to the instruments events.

An Instrument will take care of registering your events into the **Sequencer**, so the **AudioEngine** can render the contents of the instrument into audible output.

In the average application it is likely that each audio source that you desire to be a separate entity from the other sources, is registered into a unique Instrument. For instance, you can have a **SynthInstrument** for a bass synthesizer, another one for a lead synthesizer, a **SampledInstrument** for playing drumloops, etc. Anything that you basically want to be able to process / blend independently from other sources warrants its own instrument.

There is no limit on the amount of instruments you use in MWEngine, as long as the CPU of the device running the application can handle them!

## BaseInstrument

Is the base class all instruments must extend. Apart from having convenience methods to (un)register the instrument into / from the **Sequencer** all methods are _virtual declarations_ and need to be extended in your inheriting class.

### constructor / destructor

    BaseInstrument()

Constructs a new instance.

    ~BaseInstrument()

The destructor will invoke _unregisterFromSequencer_() and will _delete_ the instruments _audioChannel_.

### public methods

    bool hasEvents()

Should return whether this instrument instance holds any events that can be collected by the Sequencer. Returns false and must be implemented by inheriting classes when applicable.

    bool hasLiveEvents()

Should return whether this instrument instance holds any live events that should be made audible instantly by the Sequencer. These events are separated from _sequenced events_ (see _hasEvents_()) for clearer separation. Returns false and must be implemented by inheriting classes when applicable.

    std::vector<BaseAudioEvent*>* getEvents()

Should return a vector holding all the **BaseAudioEvent** instances registered to this instrument. These are queried by the **Sequencer** which will in turn have the **AudioEngine** render the events that are in the current Sequencer position / playback range for output. Must be implemented by inheriting classes.

    std::vector<BaseAudioEvent*>* getLiveEvents()

Should return a vector holding all the **BaseAudioEvent** instances registered to this instrument that should be rendered instantly / live. These are queried by the **Sequencer** which will in turn have the **AudioEngine** render the events that are in the current Sequencer position / playback range for output. Must be implemented by inheriting classes.

    void updateEvents()

Invoked by the Sequencer whenever a _time-related change_ (such as change in BPM or time signature) occurs. This method must be implemented by inheriting classes to update the instruments **AudioEvents** accordingly (for instance to update _sampleStart_, _sampleEnd_, _sampleLength_-properties to match the new tempo/time signature, etc.

    void clearEvents()

Should flush all registered AudioEvents from the instrument. Must be implemented by inheriting classes.

    bool removeEvent( BaseAudioEvent* aEvent )

Convenience method to remove a single given _aEvent_ from the instrument. Returns boolean value indicating whether the event has actually been removed. Must be implemented by inheriting classes.

This method is invoked by the Sequencer when, for instance, a SynthEvent has been marked as deletable (i.e. it will no longer be used by the instrument and can be disposed). As it is possible that the AudioEngine might be reading from the events buffers at this moment, the deletion is actually postponed (by marking it as deletable) until the Sequencer is querying whether the event is eligible for playback. When it finds its marked as deleted, it will _remove the event from the Instruments audioEvents-list_ and invoke this method. It is up to the instrument to determine what should happen (for instance invoke an actual destructor now it is safe to dispose the event, or keep the event in a pool if it is likely to be re-used at a later stage). 

    void registerInSequencer()

Will register the instrument instance inside the **Sequencer**. From this point on, the Sequencer will query the instrument for **AudioEvents** that are eligible for playback at the Sequencers current playback position. This method also has a safeguard to prevent the same instrument from being added multiple times.

    void unregisterFromSequencer()

Will unregister the instrument instance from the **Sequencer**. This will ensure that the instruments AudioEvents are not played back by the Sequencer. This is likely to be used only when deleting the instrument, if you wish to temporarily silence the instrument, you can mute its **AudioChannel** as this will also omit unnecessary CPU usage.

### public properties

    AudioChannel* audioChannel

Pointer to the **AudioChannel** that is used to output the instruments contents.

## SampledInstrument

A SampledInstrument is the base Instrument class to use when all its AudioEvents are **SampleEvents** (i.e. their source holds a constant value, likely from an external file). A SampledInstrument has both sequenced and live events.

### constructor / destructor

    SampledInstrument()

Will create a new SampledInstrument instance, construct its **AudioChannel**, initialize its _audioEvents_-vector and register it inside the Sequencer (see _registerInSequencer_()).

    ~SampledInstrument()

Clears the instruments _audioEvents_-vector (NOTE : this will NOT delete the individual AudioEvents). Will also invoke **BaseInstrument**-destructor by default.

### public properties

    int index

Is the index of the instruments-vector inside the Sequencer.

    std::vector<BaseAudioEvent*>* audioEvents
    std::vector<BaseAudioEvent*>* liveAudioEvents

The vectors that will hold all _sequenced_ and _live_ events for the SampledInstrument.

## SynthInstrument

A SynthInstrument describes an instrument that will synthesize its audio, rather than play back samples. It has both sequenced and live events.

### constructor / destructor

    SynthInstrument()

Will invoke the _init_-method and register the instrument inside the **Sequencer** (see _registerInSequencer_()).

    ~SynthInstrument()

Will delete the **ADSR**, **RouteableOscillator** and **AudioEvent**-vectors for both the _sequenced_ and _live_ events. Will also invoke **BaseInstrument**-destructor by default.

### public methods

**override**

    void updateEvents()

Will invoke the _invalidateProperties_ (see **SynthEvent**) for both the _sequenced_ and _live_ events.

### protected methods

    void init()

Will construct new **ADSR-**, **Arpeggiator-** and **RouteableOscillator**-instances which can be used by the added **AudioEvents** to apply envelopes and additional effects to the synthesized content. Will also initialize public properties and construct the instruments **AudioChannel** and its vectors for holding the _sequenced_ and _live_ events.

### public properties

    int waveform
    int octave
    int keyboardOctave
    float keyboardVolume

Properties of the synthesizer.
 
    bool osc2active
    int osc2waveform
    float osc2detune
    int osc2octaveShift
    int osc2fineShift

Properties of the synthesizers secondary oscillator (see **SynthEvent**).

    Arpeggiator* arpeggiator
    bool arpeggiatorActive
    RouteableOscillator *rOsc
    ADSR* adsr

The modules that are applied to the synthesized contents of the AudioEvents.

    std::vector<BaseAudioEvent*>* audioEvents
    std::vector<BaseAudioEvent*>* liveAudioEvents

The vectors that will hold the _sequenced_ and _live_ events for the SynthInstrument.