## BaseSynthEvent

A BaseSynthEvent describes an [AudioEvent](https://github.com/igorski/MWEngine/wiki/AudioEvent) that synthesizes its contents, i.e. it doesn't reference a buffer containing audio sampled from a recording, but it is self contained in providing its _buffer with audio. As such, your subclass of BaseSynthEvent (see the provided **SynthEvent** in the repository as an example) should provide your own custom methods of synthesizing content.

A BaseSynthEvent is a subclass of [BaseCacheableAudioEvent](https://github.com/igorski/MWEngine/wiki/AudioEvent#basecacheableaudioevent), meaning it is provided with the interface methods for caching its content. In order to use caching with a BaseSynthEvent, ensure **EVENT_CACHING** (see _global.h_) is set to true. If caching is enabled, the events _buffer-channels will be of _eventLength_ in size. However, if caching is disabled, the _buffer-channels size will be equal to the **BUFFER_SIZE** of the engine to omit unnecessary memory allocation.  Note that caching is disabled for _"live SynthEvents"_ as the user can adjust the instrument properties while holding during the events lifetime (e.g. the duration the "key" is held down on the "keyboard");

The **Instrument** associated with a _(Base)SynthEvent_ is the _SynthInstrument_. The actual sound generation is handled by an instance of **Synthesizer** which is held by the _SynthInstrument_.

### constructors / destructor

    BaseSynthEvent( float aFrequency, SynthInstrument *aInstrument )

Initializes a SynthEvent to render at given _aFrequency_ (in Hertz) on given _aInstrument_. By invoking _play()/stop()_ note on/off is triggered to make the Event audible. By setting its playback range and invoking _addToSequencer()_ the Event will have sequenced playback.

    BaseSynthEvent( float aFrequency, int aPosition, float aLength,
                    SynthInstrument *aInstrument, bool aAutoCache )

Used to initialize a SynthEvent for use in a _sequenced context_ (via this constructor it is immediately added to the Sequencer for timed playback). _aFrequency_ describes the pitch (in Hertz) of the note that the event will synthesize. _aPosition_ is the position (in BAR_SUBDIVISIONS) of the event _relative to the Sequencer_ (for instance a value between 0 - 15 per measure when BAR_SUBDIVISIONS is set to 16 to operate in a 16-step sequenced context). _aLength_ is the _duration of the event_ (in BAR_SUBDIVISIONS, note it is floating point). _aInstrument_ is the **SynthInstrument** the SynthEvent instance should correspond to. _aAutoCache_ describes whether the event should automatically cache its contents (see **BaseCacheableAudioEvent**)

    ~BaseSynthEvent()

Removes the event from the **Sequencer** and deletes the **ADSR** envelopes. The base destructors are also invoked recursively.

### public methods

    float getFrequency()

Returns the frequency (in Hz) of the note the SynthEvent instance should render.

    setFrequency( float value )

Set the frequency (in Hz) of the note the SynthEvent instance should render to _value_.

    ADSR* getADSR()

Returns a pointer to the ADSR instance that will apply the envelopes onto the events contents.

    invalidateProperties( int aPosition, float aLength, SynthInstrument *aInstrument )

Requests an update of the SynthEvent instances properties. _aPosition_ and _aLength_ will override the values given during construction, while _aInstrument_ describes the **SynthInstrument** the event belongs to. If _aInstrument_ is a different pointer than the one supplied during construction, the SynthEvent will remove itself from the previous instruments sequence, and attach itself to the new instruments sequence (this allows you to exchange sequenced patterns between different instruments).

If the SynthEvent was busy rendering its contents, _update will be set to true to request a delayed invocation of protected method _updateProperties_() when it is safe to do so (e.g. when no operations requiring the events _buffer are running). If the SynthEvent was idle _updateProperties_() is invoked immediately.

Note that if caching was enabled and the event is caching, a _cancel will be requested to abort the current rendering operation requested by the cache.

    calculateBuffers()

This method calculates the (new) position and duration of the SynthEvent instance from its length and position, as well as allocate the events _buffer at the size necessary to render the events contents.

If caching was enabled and auto cache is true, this method will automatically invoke _cache_() (in turn invoking a _render_()-request).

    AudioBuffer* synthesize( int aBufferLength )

Invoked by the **Sequencer** for _"live" SynthEvents_. This will invoke a _render_request for the length of given _aBufferLength_.

**override**

    mixBuffer( AudioBuffer* outputBuffer, int bufferPos,
               int minBufferPosition, int maxBufferPosition,
               bool loopStarted, int loopOffset, bool useChannelRange )

Override from **BaseAudioEvent**. Invoked by the **Sequencer** for _sequenced SynthEvents_. If caching is enabled, the base method is invoked. If caching was disabled, this method will invoke a _render_-request for the length of given _outputBuffer_s bufferSize.

**override**

    AudioBuffer* getBuffer()

Override from **BaseAudioEvent**. If caching is enabled, this will invoke a _cache_-request (subsequently invoking a _render_) if the events cache hadn't been built yet, prior to returning the buffer pointer.

**override**

    unlock()

Override from **BaseAudioEvent**. Will invoke _calculateBuffers_() if an _updateAfterUnlock-request was pending.

**override**

    cache( bool doCallback )

Override from **BaseCacheableAudioEvent**. This will invoke a _render_-request on the event instances _buffer for the full _eventLength_ of the event.

### protected methods

    updateProperties()

Will perform all operations necessary to update the properties after a previous _invalidateProperties_()-request. This will adjust the properties of the **ADSR**-instance of the SynthEvent to match the associated **SynthInstrument** envelopes and invoke _calculateBuffers_() as it is now safe to mutate the SynthEvents _buffer. After this invocation both _update and _cancel are set to false so rendering can continue / cache can be re-built.

    render( AudioBuffer* aOutputBuffer )

This will render the SynthEvents contents into given _aOutputBuffer_. Depending on the invocation, _aOutputBuffer_ is either the event instances _buffer (when caching), or a temporary buffer (for output) provided by the associated **AudioChannel**.

The body of this method should be extended by your inheriting class as a BaseSynthEvent has no logic to render audio! Keep the base class wrapping code intact to facilitate :

* calculate the renders read / write offsets (as this method should be able to render _snippets_ of the full event, instead of only being able to render the audio in one go from _eventStart_ to _eventEnd_, it should be able to render at any offset within that range for any fraction of the total _eventLength_ !!).
* be able to invoke _updateProperties_() if the events properties have been invalidated during a render
* apply the ADSR envelopes onto the rendered output

and in case caching is enabled:

* be able to cancel rendering if the event was caching
* be able to set caching as completed when the cached buffer has been filled completely

note this function is in essence what your custom SynthEvent is _all about_ : here the characteristic of the event (i.e. its unique audio content) is generated. In other words : another place to write your awesome mathematics skills!

    init( SynthInstrument *aInstrument, float aFrequency, int aPosition,
          int aLength, bool aIsSequenced )

Invoked by the constructors to set initial properties.

    int position
    float length

The position and duration of the event (in BAR_SUBDIVISIONS)

### protected properties

    SynthInstrument* _instrument

Pointer to the **SynthInstrument** this event corresponds to.

    float _frequency

Hold the values referenced by the public getters / setters defined above.

    ADSR* _adsr

An **ADSR** instance that is used to apply the instruments envelope properties onto the rendered content.

    bool _rendering

Whether the event is executing a rendering operation.

    bool _update

Whether the event is requesting an invocation of _updateProperties_ to adjust to changes.