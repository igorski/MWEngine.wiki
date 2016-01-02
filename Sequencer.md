For the use case of the Sequencer, please read "[Understanding MWEngine's core actors](https://github.com/igorski/MWEngine/wiki/MWEngine-%22core-actors%22)" first.

NOTE 1: if you are interested in controlling the playback position / tempo / loop range, etc. of a sequence, you're looking for the article on [Controlling the Sequencer](https://github.com/igorski/MWEngine/wiki/Controlling-the-Sequencer).

NOTE 2 : it is unlikely your application requires you to manually interact with the Sequencer, the base methods inside **BaseInstrument** should suffice to enqueue **AudioEvents** for playback by the **AudioEngine**. It is however, always good to understand its inner workings :)

### constructor

Non existant. Sequencer is a namespace that provides static methods and properties.

### public methods

    int Sequencer::registerInstrument( BaseInstrument* instrument )

Registers an instrument inside the Sequencer. This implies that the instruments events are eligible for playback. This method is invoked automatically by instruments during their construction. Method returns an integer value stating the instruments index inside the Sequencers instrument vector.

    bool Sequencer::unregisterInstrument( BaseInstrument* instrument )

Unregisters an instrument from the Sequencer. This implies that the instruments events are not eligible for playback. This method is invoked automatically by instruments during their destruction. Method returns a boolean value stating whether the instrument has been removed (when false, instrument wasn't registered inside the Sequencer).

    bool Sequencer::getAudioEvents( std::vector<AudioChannel*>* channels,
                                    int bufferPosition, int bufferSize,
                                    bool addLiveInstruments, bool flushChannels )

Queried by the **AudioEngine** during playback. _channels_ is a vector of AudioChannels provided by the AudioEngine, this vector will be cleared at the invocation of this method, and will only return AudioChannels with audible content (i.e. only _unmuted_ channels as even channels that have no events to play back should be returned so the engine can apply their **ProcessingChain** (for instance because a **Delay**-Processor has been applied and should continue working). _bufferPosition_ is the position of the "playback head" (relative to the beginning of the sequence range), while _bufferSize_ describes the amount of samples we'd like to retrieve for from the requested _bufferPosition_ onwards. _addLiveInstruments_ indicates whether live events should also be collected (for instant playback) and _flushChannels_ ensures the returned AudioChannels have flushed the contents that have been retrieved in a previous query.

This method returns a boolean indicating whether the requested range implies the loop should be started. This occurs when the requested end position of the range (being ( _bufferPosition_ + _bufferSize_ - 1 )) exceeds the _max_buffer_position_ of the AudioEngine (as defined by *SequencerController*s methods). The AudioEngine will then make another request from the beginning of the loop range (_min_buffer_position) for the remaining samples left in _bufferSize_. The engine will ensure _flushChannels_ is false so the events can be merged into the existing channels event contents.

A practical usage example as used by **AudioEngine** : 

AudioEngine provides a pointer to a temporary **AudioChannel**-vector, it invokes _getAudioEvents_() on the Sequencer to get all the **AudioEvents** that are audible between _bufferPosition_ and _bufferEnd_. The engine can then render the audio contents of each of these events. _bufferPosition_ is the current offset in the loop range of the sequencer. The engine invokes this method upon each iteration of its render cycle, as such the bufferPosition is incremented by the **BUFFER_SIZE** (see _global.h_) and wrapped back to the start of the sequence range once it exceeds the maximum buffer position. The value of _bufferEnd_ is in this case always the value of _bufferPosition + BUFFER_SIZE.

    void Sequencer::updateEvents()

This method will recursively invoke the _updateEvents_()-method of all registered instruments. This is invoked by the **AudioEngine** when a _change occurs that affects time_, for instance when the tempo or the time signature is changed.

    void Sequencer::clearEvents()

This method will recursively invoke the _clearEvents_()-method of all registered instruments. This ensures that no **AudioEvents** are present in the application.

    std::vector<BaseCacheableAudioEvent*>* Sequencer::collectCacheableSequencerEvents( int bufferPosition,
                                                                                       int bufferEnd )

This method will returns all _cacheable_ events (**BaseCacheableAudioEvents**) that are present in the given _bufferPosition_ to _bufferEnd_-range.

A practical usage example : 

In your application you have a lot of **SynthEvents** that are very expensive in their _render_() routines to be executed repeatedly (or simultaneously). You can _cache_ these events contents as SynthEvents extend **BaseCacheableAudioEvent** and have a caching mechanism.

Let's say your application is running in a loop of 8 measures at 120 BPM 4/4 time and rendered at 44.1 kHz. Each measure will have a length of 88200 samples. We would like to _precache_ all events of the _next measure_. At the start of each measure you can request all events for the next measure like so : 

    int startPos = ( currentMeasureNum + 1 ) * AudioEngine::bytes_per_bar;
    int endPos   = startPos + AudioEngine::bytes_per_bar;
    collectCacheableSequencerEvents( startPos, endPos );
                                    
These events can then be fed into the **BulkCacher** so their _cache_()-methods can be invoked sequentially, and all the events have their buffers cached and ready when it is their time to play.

### "internal" methods

These methods are all handled internally by the _getAudioEvents_()-method:

    void Sequencer::collectSequencedEvents( BaseInstrument* instrument,
                                            int bufferPosition, int bufferEnd )

This method will fill given _instrument_ 's **AudioChannel** with all _sequenced_ **AudioEvents** that are audible between given _bufferPosition_ and _bufferEnd_.

    void Sequencer::collectLiveEvents( BaseInstrument* instrument )

This method will fill given _instrument_ 's **AudioChannel** with all _live_ **AudioEvents** that should be audible instantly.

### public properties

    std::vector<BaseInstrument*> Sequencer::instruments

The Vector containing all instantiated instruments that are registered for playback.

    BulkCacher* Sequencer::bulkCacher

An instance of the **BulkCacher**-utility that can be used to precache eligible events prior to their playback.