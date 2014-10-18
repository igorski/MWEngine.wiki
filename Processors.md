Chances are you think the contents of your AudioChannels buffer aren't... that exciting. This is where processors come in.

A processor is basically a class that provides an operation to be performed on incoming audio. A processor can be part of a **ProcessingChain** which is nothing more than a _collection of processors_ belonging to an **AudioChannel**.

The basic infrastructure to keep in mind when working with processors is that when the audio engine is running, it will render / query the contents of a given AudioChannel, and then apply the active processors _in series_ to the signal. For instance, let's say you have an AudioChannel whose ProcessingChain holds both a **BitCrusher** and a **Filter**. What happens is that _first_ the bit crushing process is applied, after which the bit crushed signal is fed into the Filter process, which will then apply its effect onto the outgoing buffer.

MWEngine comes with a range of processors such as *BitCrusher*, *Filter*, *Formant Filter*, *Phaser*, *Delay*, *Limiter*, etc. But the engine is written in such a manner that creating your own custom DSP process is very simple. As a matter of fact, you only have to focus on the logic of the DSP process, which is the _hard bit_.

## BaseProcessor

If you wish to create a custom effect / DSP you can quickly integrate it within the MWEngine by having it extend the BaseProcessor-class.

The only method you need to override / implement is

**process**( AudioBuffer* _sampleBuffer_, bool _isMonoSource_ )

this is the method that is invoked by the engine when it is applying the ProcessingChain. Given _sampleBuffer_ is the incoming AudioBuffer, boolean value _isMonoSource_ describes whether the source of the signal was mono (the sampleBuffer can be multi channel, but these can all be equal in content, e.g. mono-aural).

All the superhuman mathematics you can come up with to add excitement to the signal should occur inside this method.

The only thing you should keep in mind is that the incoming signal is possibly multi-channel, and that you should operate on all samples inside the incoming buffer. As such it is likely the body of your process-function will look like this:

    int bufferSize = sampleBuffer->bufferSize; // size of a single buffer

    // loop through all available channels in the sampleBuffer (likely to be 2 for stereo, 1 for mono output)
    for ( int i = 0, l = sampleBuffer->amountOfChannels; i < l; ++i )
    {
        // grab a reference to the sample buffer of the current channel
        SAMPLE_TYPE* channelBuffer = sampleBuffer->getBufferForChannel( i );

        // loop through all samples inside the current channels buffer
        for ( int j = 0; j < bufferSize; ++j )
        {
            // custom operation on channelBuffer[ j ]...
        }
    }

### Making a process light on CPU resources

It is recommended that all properties of your DSP are cached outside of the _process_-method instead of re-calculating these upon each iteration.

If your operation doesn't alter the stereo spread of the incoming sampleBuffer and the source is mono, you can omit processing the remaining channels of the sampleBuffer (as their contents should be identical to the first channel) and simply clone the printed effect of the first channel onto the remaining channels, like so:

    // omit unnecessary cycles by copying the mono content
    // at the end of the first iteration of the outer/channel loop
    if ( isMonoSource )
    {
        sampleBuffer->applyMonoSource();
        break;
    }