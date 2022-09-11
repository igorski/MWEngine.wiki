Welcome to the MWEngine wiki!

In this wiki, the API for the MWEngine and related objects is exposed and additionally we delve into some use cases showing real world usage of this library.

### A musical audio engine for Android:

* [Understanding Android audio towards achieving low-latency response](https://github.com/igorski/MWEngine/wiki/Understanding-Android-audio-towards-achieving-low-latency-response)
* [Timing audio "events" in a musical context](https://github.com/igorski/MWEngine/wiki/Timing-audio-%22events%22-in-a-musical-context)
* [Optimizing CPU and memory usage](https://github.com/igorski/MWEngine/wiki/Optimizing-CPU-and-memory-usage)

### MWEngine setup:

* [Configuration and initialization](https://github.com/igorski/MWEngine/wiki/Configuration-and-initialization)
* [Configuring for two-way JNI communication](https://github.com/igorski/MWEngine/wiki/Configuring-for-two-way-JNI-communication)
* [Troubleshooting MWEngine / missing .core classes](https://github.com/igorski/MWEngine/wiki/Troubleshooting-MWEngine)

### API overview:

* [Understanding MWEngine's "Core actors"](https://github.com/igorski/MWEngine/wiki/MWEngine-%22core-actors%22)
* [Controlling volume / preventing output signal clipping](https://github.com/igorski/MWEngine/wiki/Controlling-volume)
* [Controlling the Sequencer](https://github.com/igorski/MWEngine/wiki/Controlling-the-Sequencer)
* [Processors / applying effects / DSP](https://github.com/igorski/MWEngine/wiki/Processors)
* [Making changes to the environment and audio events during playback](https://github.com/igorski/MWEngine/wiki/Making-changes-to-the-environment-and-audio-events-during-playback)

### Monitoring changes of the engine

How to follow state changes (i.e. updates of tempo, sequence position) either on the native side in C++ or via JNI in Java : 

 * [Monitoring state changes of the engine](https://github.com/igorski/MWEngine/wiki/Monitoring-state-changes-of-the-engine)

### Recording / bouncing audio to a file

 * [Recording and bouncing engine output](https://github.com/igorski/MWEngine/wiki/Recording-and-bouncing-engine-output)
 * [Recording audio from the device input](https://github.com/igorski/MWEngine/wiki/Recording-audio-from-the-device-inputs)
 * [Rendering individual samples/events to a file](https://github.com/igorski/MWEngine/wiki/Rendering-individual-samples---events-to-a-file)

### Core classes

 * [AudioBuffer](https://github.com/igorski/MWEngine/wiki/AudioBuffer)
 * [AudioChannel](https://github.com/igorski/MWEngine/wiki/AudioChannel)
 * [ChannelGroup](https://github.com/igorski/MWEngine/wiki/ChannelGroup)
 * [AudioEvent](https://github.com/igorski/MWEngine/wiki/AudioEvent)
    * [SampleEvent](https://github.com/igorski/MWEngine/wiki/SampleEvent)
    * [SynthEvent](https://github.com/igorski/MWEngine/wiki/SynthEvent)
 * [Instruments](https://github.com/igorski/MWEngine/wiki/Instruments)
 * [Sequencer](https://github.com/igorski/MWEngine/wiki/Sequencer)
 * [SequencerController](https://github.com/igorski/MWEngine/wiki/Controlling-the-Sequencer) 
 * [ProcessingChain](https://github.com/igorski/MWEngine/wiki/ProcessingChain)
 * [WaveTable](https://github.com/igorski/MWEngine/wiki/WaveTable)

### Generators

 * [Synthesizer](https://github.com/igorski/MWEngine/wiki/Synthesizer)
 * [WaveGenerator](https://github.com/igorski/MWEngine/wiki/WaveGenerator)

### Modules

 * ADSR
 * [Arpeggiator](https://github.com/igorski/MWEngine/wiki/Arpeggiator)
 * Envelope Follower
 * LFO
 * Routeable Oscillator

### Utilities

 * [BufferPool](https://github.com/igorski/MWEngine/wiki/BufferPool)
 * [BufferUtility](https://github.com/igorski/MWEngine/wiki/BufferUtility)
 * [LevelUtility](https://github.com/igorski/MWEngine/wiki/LevelUtility)
 * [Notifier/Observer](https://github.com/igorski/MWEngine/wiki/Broadcasting-messages)
 * [DiskWriter](https://github.com/igorski/MWEngine/wiki/DiskWriter)
 * [SampleManager](https://github.com/igorski/MWEngine/wiki/SampleManager)
 * [TablePool](https://github.com/igorski/MWEngine/wiki/TablePool)
 * [WaveReader](https://github.com/igorski/MWEngine/wiki/WaveReader)
 * [WaveWriter](https://github.com/igorski/MWEngine/wiki/WaveWriter)

### Java-only utilities

 * [Java Utilities](https://github.com/igorski/MWEngine/wiki/Java-Utilities)

### Usage examples:

There is an example Activity inside the repository showcasing a basic synthesis example using MikroWave's synthesis classes. Further examples are listed below:

* [Working with sample-based content](https://github.com/igorski/MWEngine/wiki/Example-:-working-with-sample-based-content)
* [Pitch shifting and resampling samples](https://github.com/igorski/MWEngine/wiki/Pitch-shifting-and-resampling-samples)
* [Creating a simple drum machine](https://github.com/igorski/MWEngine/wiki/Example-:-Creating-a-simple-drum-machine)
* [Creating a polyphonic synthesizer with on-screen keyboard](https://github.com/igorski/MWEngine/wiki/Example-:-creating-a-polyphonic-synthesizer-with-on-screen-keyboard)

### Extending the engine / adding new components

 * [Adding new components](https://github.com/igorski/MWEngine/wiki/Adding-new-components)