## SampleEvent

A SampleEvent is a direct subclass of [BaseAudioEvent](https://github.com/igorski/MWEngine/wiki/AudioEvent) and describes an AudioEvent whose source comes from an _external source_, i.e. a recording made from another source in the application, or the contents of an external file, etc. For instance : a SampleEvent can hold the contents of a recording of a snare drum, to be played back as part of a drum machine.

Additionally, a SampleEvent can also have its own playback range _relative to its own buffered content_. This means that while the regular _eventStart_, _eventEnd_ and _eventLength_-properties are used to describe the events duration and position to the Sequencer, the internal playback range will allow the event to playback snippets of its own sample buffer contents relative to the **Sequencer** s request. For instance : you have a sample of a spoken sentence : "I love this engine" and you only want to play back the word "love". You set the internal range start and end to the corresponding positions where the word "love" occurs in the buffer, and listen in awe how only this smaller range of the buffer is played back by the Sequencer, omitting the remainder of the buffer. If you set the base method _setLoopeable()_ to true, this range is now repeated continuously. Note you can alter the values for the buffer range (as well as the loopeable state!) in realtime, creating great glitchy effects. You can see this inner range as an _internal sequencer_ on top of the engine's sequencer.

### constructors / destructor

    SampleEvent( BaseInstrument* aInstrument );

Constructs a new SampleEvent and invokes its protected _init_-method. _aInstrument_ is the **SamplerInstrument** the event instance belongs to.

    ~SampleEvent();

Invokes _removeFromSequencer_-method. Note that base **BaseAudioEvent** destructor is also invoked.

### public methods

    int getBufferRangeStart()

Gets the start offset of the SampleEvents custom playback range.

    setBufferRangeStart( int value )

Sets the start offset of the SampleEvents custom playback range to _value_.

    int getBufferRangeEnd()

Gets the end offset of the SampleEvents custom playback range.

    setBufferRangeEnd( int value )

Sets the end offset of the SampleEvents custom playback range to _value_. This value cannot exceed the full length of the events _buffer (note: the length of an events AudioBuffer does not have to equal the _eventLength_-property!).

    int getBufferRangeLength()

Gets the total length of the buffer range, this can only be set by using _setBufferRangeEnd()_.

    int getPlaybackPosition()

Returns the offset of a SampleEvents current "playback-head position", when it is playing back as a live event (e.g. after having been triggered using _play()_).

    void setSample( AudioBuffer* sampleBuffer )

Sets the contents of given _sampleBuffer_ as the _buffer for the SampleEvent instance. By default this will set the internal buffer range playback equal to the _eventStart_, _eventEnd_ and _eventLength_ values for 1:1 playback of the source buffer content. When replacing an existing sample, the buffer ranges will also be set to the full sample range.

If inherited protected property _destroyableBuffer is set to true, the incoming _sampleBuffer_ is _cloned_ and unique to the SampleEvent (it will be destroyed by the base destructor upon deletion of the SampleEvent). If it set to false, the SampleEvents _buffer will be a pointer to the _sampleBuffer_. This can be used to conserve memory when sharing samples between events (for instance : re-using the same drum snare-sample between SampleEvents).

You can repeatedly call this method to update the contents of the SampleEvent instance. Previous buffers will be deleted (or not) relating to the value of _destroyableBuffer.

    bool getBufferForRange( AudioBuffer* buffer, int readPos )

Mix in the contents of the SampleEvents buffer starting at given _readPos_, returns boolean value whether or not something was written to given _buffer_.

### protected methods

    init( BaseInstrument* instrument )

Pre-initializes instance properties.

### protected properties

    int _bufferRangeStart
    int _bufferRangeEnd
    int _bufferRangeLength

Hold the values of the public getters / setters described above. Note _bufferRangeLength is calculated internally by the bufferRangeStart / bufferRangeEnd-setters.

    BaseInstrument* _instrument

The **SampledInstrument** the event belongs to.