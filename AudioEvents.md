For the use case of an AudioEvent, please read "[Understanding MWEngine's core actors](https://github.com/igorski/MWEngine/wiki/MWEngine-%22core-actors%22)" first.

AudioEvents should be seen as value objects, describing the state of an _instrument_. For instance : the AudioEvents of a _SynthInstrument_ are notes that should be synthesized individually.

More specifically : an AudioEvent defines a space in time when the instrument should _do something_ for a _given length_ of time. It is used in conjunction with the Sequencer, which will request events within a specific range ("time slot") from the instrument the event belongs to. If the events lifetime is in the given range, the instrument will return the event so the Sequencer can make it audible in the audio engine.

AudioEvents are eligible for audio output as long as they are present in the Sequencer (see specific inheriting classes **SampleEvent** and **BaseSynthEvent** for lifetime-usage examples.

## BaseAudioEvent

The core class that describes the methods and interface for an AudioEvent (when referring to an AudioEvent, we're referring to a _BaseAudioEvent_ or any of its inheriting classes.

### constructor / destructor

**BaseAudioEvent**()

Creates a new instance of BaseAudioEvent. No buffer is available after construction (BaseAudioEvent is a _core class_ and should be extended to be of any use within the MWEngine).

**~BaseAudioEvent**()

Will invoke protected property _destroy_() (see below).

### public methods

_int_ **getSampleLength**()

Retrieves the length of the AudioEvent. More specifically, this is the length in samples the event is audible.

**setSampleLength**( int _value_ )

Sets the length of the AudioEvents audible duration to given _value_.

_int_ **getSampleStart**()

Retrieves the offset at which the AudioEvent starts playing / becomes audible. This is _relative to the Sequencer_.

**setSampleStart**( int _value_ )

Sets the offset at which the AudioEvent starts playing / becomes audible to given _value_.

_int_ **getSampleEnd**()

Retrieves the offset at which the AudioEvent stops playing / becomes inaudible. This is _relative to the Sequencer_.

**setSampleEnd**( int _value_ )

Sets the offset at which the AudioEvent stops playing / becomes inaudible to given _value_.

Example : let's assume the Sequencer tempo is 120 BPM in 4/4 time. The output sample rate is 44.1 kHz, meaning a single measure holds 88200 samples. We have an AudioEvent whose audible duration should last for a quarter measure. It's _sampleLength_ as such should be ( 88200 / 4 == ) 22050 samples.

We'd like the event to become audible on the third beat of the measure. It's _sampleStart_ should then be at (88200 / 4 * 3 == ) 66150 samples.

We don't like the events audio to be cut off before having played for the total _sampleLength_, as such its _sampleEnd_ should be at ( sampleStart 66150 + sampleLength 22050 == ) 88200 samples.

_bool_ **deletable**()

Whether the AudioEvent instance can be deleted.

**setDeletable**( bool _value_ )

Whether the AudioEvent instance is deletable. If boolean _value_ is true, the next time the Sequencer requests events from the AudioEvent instance's associated instrument, it will check whether it is _deletable_() and then remove it from the instruments queue, so it can be actually deleted. The reason of delegating this action instead of directly invoking **delete** on the instance is to overcome deletion of of the instance _when it is in use_, which will crash the engine, violently (for instance because it tries to read from the events buffer which has been deleted by the events destructor).

_bool_ **isEnabled**()

Whether the AudioEvent instance is enabled. When false, the event will not be queried to see whether it is eligible for playback.

**setEnabled**( bool _value_ )

Enable / disable the AudioEvent instance.

**lock**()

Locks the AudioEvent. This will set protected property _locked_ to true, which should act as an instruction that the events resources are now being mutated. This can be used to prevent deletion of buffers which are currently being read from by the **AudioEngine**. Note that locking is only beneficial when shared resources / pointers will be deleted / allocated anew.

**unlock**()

Unlocks the AudioEvent. If protected property _updateAfterUnlock_ is true, it implies that a request for a mutation of the events resources has been made during a lock. You can add logic in your inheriting class to handle upon this situation (e.g. performing a delayed updates of properties).

_bool_ **isLocked**()

Whether the AudioEvent is locked. Queried by the engine prior to mixing in the events buffer contents. See _lock_().

**mixBuffer**( AudioBuffer* _outputBuffer_, int _bufferPos_,
               int _minBufferPosition_, int _maxBufferPosition_,
               bool _loopStarted_, int loopOffset, bool _useChannelRange_ )

Queried by the **Sequencer** when the AudioEvent is audible and its contents should be mixed into its associated **AudioChannel** buffer by the **AudioEngine**. As such, it is unlikely you will ever have to call this method manually from your application (nor override it).

Given _outputBuffer_ is the **AudioBuffer** the events contents should be mixed into. _bufferPos_ describes the _sequencers playback position_, and is queried against the AudioEvents _sampleStart_ to verify at which offset the buffer mix operation should occur. _minBufferPosition_ and _maxBufferPosition_ describe the Sequencers playback range, which are queried to determine whether the AudioEvent is audible because the Sequencer has started its loop and the event is at the opposite end of the loop range (see arguments _loopStarted_ and _loopOffset_ which describe this situation and the amount of samples that should be rendered from the range's start after the loop commences). Additionally, _useChannelRange_ describes whether the event is part of an **AudioChannel** that has its own loop range, separated from the Sequencers range.

During this functions execution the AudioEvent is _locked_.

_AudioBuffer_* **synthesize**( int _aBufferLength_ )

Returns an **AudioBuffer** whose contents are rendered by this invocation. This method can be used to describe a "live event" (e.g. a synthesizer event that should be made audible on the spot, for instance after pressing a key on a keyboard).

_AudioBuffer_* **getBuffer**()

Retrieves a pointer to the AudioEvent instances buffer.

### protected methods

**destroy**()

Invoked by the destructor. Can be overridden to provide custom cleanup behaviour in inheriting classes. By default, it will invoke protected method _destroyBuffer_.

### protected properties

_int_  _sampleStart
_int_  _sampleEnd
_int_  _sampleLength
_bool_ _enabled
_bool_ _deleteMe
_bool_ _locked

Hold the values triggered by the public getters and setters, described above. By default an AudioEvent is _enabled_.

_bool_ _updateAfterUnlock

Whether to perform an update operation when public method _unlock_() is invoked. This property can be set in custom update operations (for instance: you have an inheriting class and part of its update operation is a mutation to the buffer, in order to prevent disposing of memory that is in use, you can set this flag and postpone the operation in your custom override of the _unlock_()-method).

_AudioBuffer_* _buffer
_bool_ _destroyableBuffer

Describes whether this event may invoke a **delete** upon its buffer when the event is destructed (by default this is set to _true_). Consider an example where the event is part of a synthesizer and thus likely manages its own buffer contents. It is acceptable (and desired!) for this event to delete the buffer contents when it is destructed. If the event was part of a drum machine, and its buffer would be a pointer to a _shared resource_ (for instance a snare drum sound that is re-used in other events), the pointer to its buffer _should not be deleted_ as the other events that point to this resource, would become unusable. In this situation manage the buffer deletion from outside this class.

**destroyBuffer**()

Will delete the buffer contents when the AudioEvent has its _destroyableBuffer_-property set to true (see protected properties).

## BaseCacheableAudioEvent

TODO : documentation is in progress. If the update of this page takes too long for your liking and you'd like to ask a question, refer to the contact page at [www.igorski.nl](http://www.igorski.nl)

## SampleEvent

TODO : documentation is in progress. If the update of this page takes too long for your liking and you'd like to ask a question, refer to the contact page at [www.igorski.nl](http://www.igorski.nl)

## BaseSynthEvent

TODO : documentation is in progress. If the update of this page takes too long for your liking and you'd like to ask a question, refer to the contact page at [www.igorski.nl](http://www.igorski.nl)