As soon as the **AudioEngine**::_start()_-method has been invoked, the engine is ready _and continuously looking_ to render audio output. However, in most applications you will not need to extend the AudioEngine nor **Sequencer** to get your musical mayhem going (as en-queing and de-queing of **AudioEvents** is delegated to their respective **Instruments**, which have their own chapter inside the Wiki).

You will however need to exert control on what the Sequencer _should be doing_, which can be done using one of the following methods: 

## From C++ using SequencerAPI

TODO: write up

## From Java using NativeAudioRenderer

TODO: write up

