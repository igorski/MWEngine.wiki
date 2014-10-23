An Instrument is basically a convenient wrapping object which provides you with a unique **AudioChannel** (a "channel strip" on the mixer) and an interface to add **AudioEvents** to the Sequencer. Additionally, the AudioChannel provides the instrument with a unique **ProcessingChain** which can apply DSP effects solely to the instruments events.

An Instrument will take care of registering your events into the **Sequencer**, so the **AudioEngine** can render the contents of the instrument into audible output.

In the average application it is likely that each audio source that you desire to be a separate entity from the other sources, is registered into a unique Instrument. For instance, you can have a **SynthInstrument** for a bass synthesizer, another one for a lead synthesizer, a **SamplerInstrument** for playing drumloops, etc. Anything that you basically want to be able to process / blend independently from other sources warrants its own instrument.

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

Should return whether this instrument instance holds any events that can be collected by the Sequencer. Must be implemented by inheriting classes.

    bool hasLiveEvents()

Should return whether this instrument instance holds any live events that should be made audible instantly by the Sequencer. These events are separated from _sequenced events_ (see _hasEvents_()) for clearer separation. Must be implemented by inheriting classes.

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

    void registerInSequencer()

Will register the instrument instance inside the **Sequencer**. From this point on, the Sequencer will query the instrument for **AudioEvents** that are eligible for playback at the Sequencers current playback position. This method also has a safeguard to prevent the same instrument from being added multiple times.

    void unregisterFromSequencer()

Will unregister the instrument instance from the **Sequencer**. This will ensure that the instruments AudioEvents are not played back by the Sequencer. This is likely to be used only when deleting the instrument, if you wish to temporarily silence the instrument, you can mute its **AudioChannel** as this will also omit unnecessary CPU usage.

## SamplerInstrument

## SynthInstrument

TODO : write up on these.

If you can't wait and have a burning question, send a message using the contact form on www.igorski.nl