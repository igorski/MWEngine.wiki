Please read "[Understanding MWEngine's core actors](https://github.com/igorski/MWEngine/wiki/MWEngine-%22core-actors%22)" first to understand how AudioEvents relate to the engine.

AudioEvents should be seen as value objects, describing an action of an _instrument_. For instance : the AudioEvents of a _SynthInstrument_ are notes that should be synthesized individually, the AudioEvents of a _SampledInstrument_ are pre recorded samples, etc. Events can start playing at any given moment (using _start()/stop()_) or can be sequenced to play back at a specific time.

When sequenced: an AudioEvent defines a moment in time when the instrument should _do something_ for a _given length_ of time. During playback, the **Sequencer** will request events within a specific range ("time slot") from the instrument the event belongs to. If the events lifetime is within the given range, the instrument will return the event so the Sequencer can make it audible in the audio engine.

Note that of the following classes, all those prefixed with "_Base_" should be extended prior to use, they describe and implement universal methods that should be shared between events of their type, but when used in an application you'll notice they remain frighteningly quiet!

## BaseAudioEvent

The core class that describes the methods and interface for an AudioEvent (when referring to an AudioEvent, we're referring to a _BaseAudioEvent_ or any of its inheriting classes.

### constructor / destructor

    BaseAudioEvent()

Creates a new instance of BaseAudioEvent. No buffer is available after construction (BaseAudioEvent is a _core class_ and should be extended to be of any use within the MWEngine).

    BaseAudioEvent( BaseInstrument* instrument );

Creates a new instance of BaseAudioEvent and instantly associates given _instrument_ as the Instrument that will play back the audio event (after addition to the sequencer or when triggering live playback using _play()_ and _stop()_). Also see _setInstrument()_

    ~BaseAudioEvent()

Will invoke protected property _destroy_() (see below).

### public methods

    void play()

Instant playback of the Event by adding it as a live event of its instrument (which means: scheduled for immediate playback!). For SampleEvents: when the Events sample has been played in its entirety (and hasn't been flagged as loopeable), it is automatically removed as a live event from the Sequencer. You can use this for live auditioning of the SampleEvents contents, or for creating Akai PMC style drum pad pummeling applications ;) For (Base)SynthEvents: the Event will keep playing until _stop()_ has been explicitly called.

    void stop()

Immediately halts playback of an Event that has been triggered by using aforementioned _play()_-method.

    addToSequencer()

Adds the AudioEvent to its associated instruments event queue, so the **Sequencer** can make the event eligible for playback.

    removeFromSequencer()

Removes the AudioEvent from the **Sequencer**.

    int getEventLength()

Retrieves the length of the AudioEvent. More specifically, this is the length in _samples_ the event is audible.

    setEventLength( int value )

Sets the length of the AudioEvents audible duration to given _value_.  Invoking this method will also set the _eventEnd_ relative to the existing _eventStart_ value.

    int getEventStart()

Retrieves the offset at which the AudioEvent starts playing / becomes audible. This is _relative to the Sequencers range_. This value describes the position in _samples_.

    setEventStart( int value )

Sets the offset at which the AudioEvent starts playing / becomes audible to given _value_. This offset is in _samples_, for positioning the event using musical concepts, see _positionEvent()_.

    int getEventEnd()

Retrieves the offset at which the AudioEvent stops playing / becomes inaudible. This is _relative to the Sequencer_.

    setEventEnd( int value )

Sets the offset of the last audible sample for the AudioEvent, beyond this value the event stops playing / becomes inaudible. If an event should play in its entirety (f.i. playing all the samples in its buffer when dealing with a _SampleEvent_), invoking this method is unnecessary ( _setEventStart()_ and _setEventLength()_ will suffice ). If however only a subset of the full buffer contents should be played, you can set the events end to be lower than the full value ( eventStart + eventLength ). Also, for loopeable events, event end can exceed beyond the value of ( eventStart + eventLength ).

Example : let's assume the Sequencer tempo is 120 BPM in 4/4 time. The output sample rate is 44.1 kHz, meaning a single measure holds 88200 samples. We have an AudioEvent whose audible duration should last for a quarter measure. It's _eventLength_ as such should be ( 88200 / 4 == ) 22050 samples. The maximum read pointer index for this range is (( 88200 - 1 ) == ) 88199 (we subtract 1 because samples start playing at offset 0).

We'd like the event to become audible on the third beat of the measure. Its _eventStart_ should then be at _round( 88199 / 4 * 3 )_ == ) 66149 samples.

We don't like the events audio to be cut off before having played for the total _eventLength_, as such its _eventEnd_ should be at ( eventStart 66149 + eventLength 22050 == ) 88199 samples.

    void positionEvent( int startMeasure, int subdivisions, int offset )

Positions the AudioEvent within the Sequencer using musical timing concepts. This results in strict "on the grid" timing, if you wish to user higher precision to create early / late drifting notes / swing, see _setEventStart()_ and _setEventEnd()_. _startMeasure_ describes in which measure the event starts playing (the 1st measure starts at 0), _subdivisions_ describes the amount of "steps" we distinguish in each measure (e.g. _16_ for 16 steps within a single measure), _offset_ describes the offset at which to position the event as a subset of the amount of subdivisions. For example : _positionEvent( 0, 16, 4 )_ positions the AudioEvent one quaver into the first measure whereas _positionEvent( 1, 32, 4 )_ positions the AudioEvent at one eight note into the second measure.

    void setStartPosition( float value )
    void setEndPosition( float value )
    void setDuration( float value )

Are the equivalent of _setEventStart()_, _setEventEnd()_ and _setEventLength()_. Instead of defining a position in samples, you can use seconds here.

    float getStartPosition()
    float getEndPosition()
    float getDuration()

Are the equivalent of _getEventStart()_, _getEventEnd()_ and _getEventLength()_. Instead of returning a value in samples, a value in seconds is returned. NOTE: when adjusting the tempo in the Sequencer, all existing playback range values are updated by the same ratio.

    bool isLoopeable()

Whether this event instance can loop its contents.

    setLoopeable( bool value )

Enable / disable looping for this event instance. When true, as soon as the sequencer has played this AudioEvents buffer in its entirety, the sequencer will immediately play back the events contents from the beginning (in other words making the events buffer contents audible throughout for the duration of _eventLength_ rather than the the (potentially shorter) duration of its AudioBuffer). See _SampleEvent_.

    int getReadPointer()

Retrieves the offset of the AudioEvents internal "playback-head position" when the AudioEvent is loopeable. For instance: if the events duration lasts for 500 samples, but the buffer is only 300 samples long, this pointer will read from the beginning of the buffer for another 200 samples.

    float getVolume()

Retrieves the output volume of the event. An AudioEvent can have its own volume relative to the AudioChannel it is rendered in. By default, MWEngine will mix AudioEvents into the output at their specified volume (see _mixBuffer()_), but you can extend this logic in your inheriting AudioEvent-classes to for instance : switch samples (to treat volume as "velocity" in SampleEvents) or to synthesize audio at alternate properties (for instance : adding a percussive "snap" to loud SynthEvents and omitting this for events at a lower volume), etc.

    setVolume( float value )

Sets the output volume of the event to _value_.

    bool isDeletable()

Whether the AudioEvent instance can be deleted (also see _removeEvent_ in **BaseInstrument**).

    setDeletable( bool value )

Whether the AudioEvent instance is deletable. If boolean _value_ is true, the next time the Sequencer requests events from the AudioEvent instance's associated instrument, it will check whether it is _deletable_() and then remove it from the instruments queue, so it can be actually deleted. The reason of delegating this action instead of directly invoking **delete** on the instance is to overcome deletion of of the instance _when it is in use_, which will crash the engine, violently (for instance because it tries to read from the events buffer which has been deleted by the events destructor).

    bool isEnabled()

Whether the AudioEvent instance is enabled. When false, the event will not be queried (by the Sequencer) to see whether it is eligible for playback.

    setEnabled( bool value )

Enable / disable the AudioEvent instance for sequenced playback.

    lock()

Locks the AudioEvent. This will set protected property _locked_ to true, which should act as an instruction that the events resources are now being mutated. This can be used to prevent deletion of buffers which are currently being read from by the **AudioEngine**. Note that locking is only beneficial when shared resources / pointers will be deleted / allocated anew.

    unlock()

Unlocks the AudioEvent. If protected property _updateAfterUnlock_ is true, it implies that a request for a mutation of the events resources has been made during a lock. You can add logic in your inheriting class to handle upon this situation (e.g. performing a delayed updates of properties).

    bool isLocked()

Whether the AudioEvent is locked. Queried by the engine prior to mixing in the events buffer contents. See _lock_().

    mixBuffer( AudioBuffer* outputBuffer, int bufferPos,
               int minBufferPosition, int maxBufferPosition,
               bool loopStarted, int loopOffset, bool useChannelRange )

Queried by the **Sequencer** when the AudioEvent is audible (i.e. _eventStart_ and _eventEnd_ are within range of the current sequencer position) and its contents should be mixed into its associated **AudioChannel** buffer by the **AudioEngine**. As such, you shouldn't call this method manually.

Given _outputBuffer_ is the **AudioBuffer** the events contents should be mixed into. _bufferPos_ describes the _sequencers playback position_, and is queried against the AudioEvents _eventStart_ to verify at which offset the buffer mix operation should occur. _minBufferPosition_ and _maxBufferPosition_ describe the Sequencers playback range, which are queried to determine whether the AudioEvent is audible because the Sequencer has started its loop and the event is at the opposite end of the loop range (see arguments _loopStarted_ and _loopOffset_ which describe this situation and the amount of samples that should be rendered from the range's start after the loop commences). Additionally, _useChannelRange_ describes whether the event is part of an **AudioChannel** that has its own loop range, separated from the Sequencers range.

This function is what makes an event "play" when it is a sequenced event. Note that during execution the AudioEvent is _locked_.

    BaseInstrument* getInstrument()

Returns the instrument that is responsible for playing back the event.

    void setInstrument( BaseInstrument* instrument )

Sets the instrument that is responsible for playing back the event. The instrument has the responsibility of playing back the event using either the sequencer or instantaneously as a live event. You are free to assign an existing audioEvent to a different instrument at any time. Note: certain subclasses of AudioEvents require that appropriate Instrument subclass (e.g. _SynthInstrument_ for a _(Base)SynthEvent_, _SampledInstrument_ for a _SampleEvent_, etc).

    AudioBuffer* synthesize( int aBufferLength )

Returns an **AudioBuffer** whose contents are rendered by this invocation. This method can be used to describe a "live event" (e.g. a synthesizer event that should be made audible on the spot, for instance after pressing a key on a keyboard).

    AudioBuffer* getBuffer()

Returns a pointer to the AudioEvent instances buffer.

    void setBuffer( AudioBuffer* buffer, bool destroyable )

Sets the buffer content of the BaseAudioEvent to given _buffer_. _destroyable_ indicates whether the AudioEvent can destroy the buffer contents when the event itself is destroyed (not recommended when sharing the same buffer pointer over multiple events).

    bool hasBuffer()

Whether the AudioEvent contains an AudioBuffer. A BaseAudioEvent contains no buffer after construction until manually setting the buffer.

### protected methods

    destroy()

Invoked by the destructor. Can be overridden to provide custom cleanup behaviour in inheriting classes. By default, it will invoke protected method _destroyBuffer_.

    destroyBuffer()

Will delete the buffer contents when the AudioEvent has its _destroyableBuffer_-property set to true (see protected properties).

### public properties

    bool isSequenced

Whether the event is sequenced, or is a "live" event that is made audible instantly.

### protected properties

    int  _eventStart
    int  _eventEnd
    int  _eventLength
    int  _readPointer
    bool _enabled
    bool _loopeable
    bool _deleteMe
    bool _locked
    float _volume

Hold the values triggered by the public getters and setters, described above. By default an AudioEvent is _enabled_ and its output volume is +1.0 (MAX_PHASE).

    bool _updateAfterUnlock

Whether to perform an update operation when public method _unlock_() is invoked. This property can be set in custom update operations (for instance: you have an inheriting class and part of its update operation is a mutation to the buffer, in order to prevent disposing of memory that is in use, you can set this flag and postpone the operation in your custom override of the _unlock_()-method).

    AudioBuffer* _buffer
    bool _destroyableBuffer

Describes whether this event may invoke a **delete** upon its buffer when the event is destructed (by default this is set to _true_). Consider an example where the event is part of a synthesizer and thus likely manages its own buffer contents. It is acceptable (and desired!) for this event to delete the buffer contents when it is destructed. If the event was part of a drum machine, and its buffer would be a pointer to a _shared resource_ (for instance a snare drum sound that is re-used in other events), the pointer to its buffer _should not be deleted_ as the other events that point to this resource, would become unusable. In this situation manage the buffer deletion from outside this class.

## BaseCacheableAudioEvent

A BaseCacheableAudioEvent is a convenient subclass of **BaseAudioEvent** that provides an interface allowing you to cache the contents of the event. If you're creating an extension of a BaseCacheableAudioEvent, you're likely to be creating an events that synthesizes audio, as **SampleEvent** s are cached by their nature!

A practical use case would be a synthesized event that uses expensive mathematical operations to generate a soundwave. Instead of re-rendering this content each time the event should be played, we can cache the first render and read from the cached buffer for all repeated read cycles, until the contents of the cache should be invalidated (for instance : because a property affecting the rendering soundwave changes) and rebuilt.

### constructor / destructor

    BaseCacheableAudioEvent();
    ~BaseCacheableAudioEvent();

Nothing inside these. Keep in mind that the base class _BaseAudioEvent_-destructor is executed as well upon deletion.

### public methods

    bool isCached()

Whether this event contains cached content.

    setBulkCacheable( bool value )

Whether this event can be cached as part of a larger queue using the **BulkCacher** utility.

    setAutoCache( bool value )

Whether this event should automatically cache its contents. When true, the rendering method of the event can query protected property _autoCache to check whether it should immediately write the rendered contents into the cache buffer.

    cache( bool doCallback )

Starts a caching invocation. This can render the content "offline" (i.e. without having to immediately return the rendered content for playback to the **AudioEngine**). As such, this method can be invoked to prepare a particularly expensive events contents prior to playback (for instance : when the application is idle).

_doCallback_ describes whether the event should inform the BulkCacher it has completed its caching when completed. This allows the BulkCacher to continue caching the next event in the queue.

    resetCache()

Resets the _cacheWriteIndex (the progress of the cache routine) and sets protected property _cachingCompleted to false.

### protected properties

    bool _cancel

Can be queried during a render / cache routine to check whether caching should be cancelled (for instance: properties affecting the rendered content change during rendering of the cache).

    bool _caching

Can be queried during a render routine to check whether the rendered samples should also be written into the cache buffer.

    bool _cachingCompleted
    bool _bulkCacheable

Properties used by the public getters described above.

    int _cacheWriteIndex

A "write pointer" that tracks the caching progress. You can for instance cache when contents are requested (i.e. don't cache everything at once, but cache small snippets for each subsequent render invocation) and increment this index. When the index is equal to the buffers length (in turn equal to __eventLength_) the caching sequence has completed.

## Subclasses

Out of the box MWEngine provides a few sub classes to AudioEvents for different contexts, these are:

 * [SampleEvent](https://github.com/igorski/MWEngine/wiki/SampleEvent)
 * [SynthEvent](https://github.com/igorski/MWEngine/wiki/SynthEvent)