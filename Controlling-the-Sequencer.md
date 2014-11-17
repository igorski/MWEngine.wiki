As soon as the **AudioEngine**::_start()_-method has been invoked, the engine is ready _and continuously looking_ to render audio output. However, in most applications you will not need to extend the AudioEngine nor **Sequencer** to get your musical mayhem going (as en-queing and de-queing of **AudioEvents** is delegated to their respective **Instruments**, which have their own chapter inside the Wiki).

You will however need to exert control on what the Sequencer _should be doing_, which can be done using one of the following methods: 

## From C++ using SequencerAPI

The **AudioEngine** and **Sequencer** provide static / global methods that are shared among the actors of the MWEngine. To send directives regarding the sequence / loop state, you must construct a new instance of **SequencerAPI** : 

    SequencerAPI::SequencerAPI()

After which you can [configure the engine](https://github.com/igorski/MWEngine/wiki/Configuration-and-initialization) :

    void prepare( int aBufferSize, int aSampleRate, float aQueuedTempo,
                  int aTimeSigBeatAmount, int aTimeSigBeatUnit )

Where _aBufferSize_ is the desired buffer size (will overwrite the _AudioEngineProps_ defined in _global.h_) and _aSampleRate_ is the desired sample rate (will overwrite the _AudioEngineProps_ defined in _global.h_). As optimal buffer sizes and sample rates differ per device, it is best to use this dynamic approach when initializing the engine (only invoke the _start()_-thread of the **AudioEngine** after this preparation routine).

_aQueuedTempo_ describes the tempo (in BPM) at which the sequence runs (for instance 120.0). _aTimeSigBeatAmount_ and _aTimeSigBeatUnit_ describe the time signature at which the sequence runs (beat amount describes the upper numeral in a time signature, for instance the "3" in 3/4, where as beat unit describes the lower numeral, i.e.: the "4" in 3/4).

## From Java using NativeAudioRenderer

TODO: write up
