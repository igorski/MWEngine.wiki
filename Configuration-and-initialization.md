## Configuration

The main MWEngine configuration is described in _global.h_ first up there is the compile time defined constant _PRECISION_ which indicates the resolution of the samples (in global constant _SAMPLE_TYPE_). If _PRECISION_ is defined as 1, samples will be of a 32-bit floating point type _float_. When _PRECISION_ is defined as 2, samples will be of 64-bit double precision floating point type _double_. Generally speaking, most Android devices have a negligible difference in CPU consumption between the two, but note that while 64-bit floating point gives better audio quality, it also consumes twice the memory.

The other configuration values you can edit at runtime, but note that the render thread must be restarted when changing these. These configurations are :

    namespace AudioEngineProps
    {
        const int INPUT_CHANNELS   = 1;
        const int OUTPUT_CHANNELS  = 2;
        const bool CHANNEL_CACHING = false;
        const bool EVENT_CACHING   = false;

        extern int SAMPLE_RATE;
        extern int BUFFER_SIZE;
    }

_INPUT_CHANNELS_ describe how many input we can use for recording audio, this is likely to be 0 (if you don't require audio recording) or 1 (to use the internal microphone of the Android device) in most applications.

_OUTPUT_CHANNELS_ describe how many output channels the engine will render. This value must be 1 at a minimum (mono output) and can be as high as you desire, but most applications will suffice with 2 channels for stereo output.

_CHANNEL_CACHING_ describes whether the output of an *AudioChannel* and its *ProcessingChain* can be cached. This has the benefit that a static channel (i.e. repeatedly playing the same contents through the same processing chain) doesn't need to re-render its contents when looping, but can read from a cache. This frees up CPU resources for rendering other channels but comes at the expense of a higher memory consumption. Note that ProcessingChains that contain non-cacheable effects (for instance: delays or oscillated effects) will use the cached buffer until hitting the first processor that isn't cacheable (after which the processor will process the signal as usual).

_EVENT_CACHING_ describes whether AudioEvents will cache their buffer contents. This is currently only implemented by *SynthEvent* (as a basic *SampleEvent* will contain a fully cached sample buffer by design). If a SynthEvent (one that gets played frequently) has a particularly expensive synthesis routine, it can cache its buffer after it has been synthesized fully. This has the benefit that it frees up CPU resources upon repeated plays, but like all caching routines comes at the expensive of using more memory. Note that when the properties of the event change (properties that affect the outcome of the synthesized buffer!) the cache should be invalidated so it can be rebuilt.

_SAMPLE_RATE_ (in Hz) and _BUFFER_SIZE_ (in samples) must be defined prior to engine start (see _sequencer_api.h_'s "prepare"-method) and **cannot** be fixed inside the compiled application as optimal sample rates and buffer size differ per device (query the [Android AudioManager](http://developer.android.com/reference/android/media/AudioManager.html) from the Java SDK to fetch these).