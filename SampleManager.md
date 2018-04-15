When creating an application that is heavy on playing back prerecorded samples, you require a simple way to store and manage all required samples.

_MWEngine_ cannot read samples directly from disk (and likely never will due to performance concerns). Instead, samples need to be loaded into RAM. The benefit here is that they are instantly available for live playback as well as being available for reuse.

For instance: if you need to play the same sample at a fixed interval or simultaneously, you create several [SampleEvents](https://github.com/igorski/MWEngine/wiki/SampleEvent) as each specifies the unique properties of their playback (e.g. start time/position, duration, etc.). The sample they reference however, is _not unique_. Each SampleEvent will reference the same sample (using _SampleEvent.setSample()_) which points to an entry inside the _SampleManager_. As such, no duplicate contents are allocated in memory.

## storing samples

    setSample( std::string identifier, AudioBuffer* buffer, unsigned int sampleRate )

By using above method, the audio contents describes in given _buffer_ are stored under key _identifier_ inside the SampleManager. _sampleRate_ is necessary as samples can have [different sample rates](https://github.com/igorski/MWEngine/wiki/Pitch-shifting-and-resampling-samples) as the sample rate of the engine. Sample rate is specified in Hz.

## accessing samples and their properties

    bool hasSample( std::string identifier )

Queries whether a sample has been registered under given _identifier_.

    getSample( std::string identifier )

Retrieves the **AudioBuffer** registered under given _identifier_. If no sample has been registered under given identifier, 0 is returned.

    int getSampleLength( std::string identifier )

Returns the length (in samples) of the **AudioBuffer** registered under given _identifier_. If no sample has been registered under given identifier, 0 is returned.

    int getSampleRateForSample( std::string identifier )

Returns the sample rate (in Hz) of the sample registered under given _identifier_. If no sample has been registered under given identifier, the sample rate of the engine is returned.

## cleaning up after yourself

If you no longer need to use a sample inside your application, you are free to remove it from the SampleManager:

    removeSample( std::string identifier, bool free)

Where _identifier_ is the unique identifier used to register the sample and _free_ indicates whether to free the memory allocated to hold the sample data (when true).

    flushSamples();

Will remove _all_ samples registered inside the SampleManager and free the memory allocated to them.

Be aware that prior to removing a sample, you must ensure that all _SampleEvents_ that referenced said sample, are no longer registered in the Sequencer / have been disposed as otherwise you're waiting for a violent crash to happen.

## Using SampleManager in Java

You can use _SampleManager_ to your hearts desire directly from Java, however setting the samples AudioBuffers can be done more easily using the appropriate wrapper methods describes in [JavaUtilities](https://github.com/igorski/MWEngine/wiki/Java-Utilities)