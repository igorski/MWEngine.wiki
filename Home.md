Welcome to the MWEngine wiki!

In this wiki, the API for the MWEngine and related objects is exposed and additionally we delve into some use cases showing real world usage of this library.

### A musical audio engine for Android:

* [Understanding Android audio towards achieving low-latency response](https://github.com/igorski/MWEngine/wiki/Understanding-Android-audio-towards-achieving-low-latency-response)
* [Timing audio "events" in a musical context](https://github.com/igorski/MWEngine/wiki/Timing-audio-%22events%22-in-a-musical-context)
* [Optimizing CPU and memory usage](https://github.com/igorski/MWEngine/wiki/Optimizing-CPU-and-memory-usage)

### MWEngine setup:

* [Configuration and initialization](https://github.com/igorski/MWEngine/wiki/Configuration-and-initialization)
* [Configuring for two-way JNI communication](https://github.com/igorski/MWEngine/wiki/Configuring-for-two-way-JNI-communication)

### API overview:

* [Understanding MWEngine's "Core actors"](https://github.com/igorski/MWEngine/wiki/MWEngine-%22core-actors%22)
* [Processors / applying effects / DSP](https://github.com/igorski/MWEngine/wiki/Processors)

TODO : write pages on Sequencer API / classes of note, etc. If you have a burning question, send a message to my Github account or contact me via e-mail (see www.igorski.nl for contact form).

### Core classes

 * [AudioBuffer](https://github.com/igorski/MWEngine/wiki/AudioBuffer)
 * [AudioChannel](https://github.com/igorski/MWEngine/wiki/AudioChannel)
 * [AudioEvents](https://github.com/igorski/MWEngine/wiki/AudioEvents)
 * [Instruments](https://github.com/igorski/MWEngine/wiki/Instruments)
 * [Sequencer](https://github.com/igorski/MWEngine/wiki/Sequencer) 

### Usage examples:

The example code is written in Java, assuming exposal of the MWEngine through JNI. For those interested in using the MWEngine solely through C++, the same methods and properties will hold up, just remember to use pointer operators where applicable ;)

* [Example : Working with sample-based content](https://github.com/igorski/MWEngine/wiki/Example-:-working-with-sample-based-content)
* [Example : Creating a simple drum machine](https://github.com/igorski/MWEngine/wiki/Example-:-Creating-a-simple-drum-machine)