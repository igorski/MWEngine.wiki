MWEngine can record and bounce audio output to .WAV files out of the box (if you wish to use your own custom implementation, see _utilities/diskwriter.h_ for a basic outline) as this page will document:

## Recording snippets

MWEngine does not write audio onto the device's file system during rendering as this will degrade performance, instead MWEngine stores recorded audio within memory, and writes the contents to disk after recording or when the memory allowance is exceeded (at which point the currently recorded snippet is written to a file and memory cleared so recording of the next snippet can continue).

In order to prevent exhausting all available memory the recording thus works in iterations. When triggering the recording state, a maximum amount of buffers to write should be specified. Note this does _not_ specify the total recording length (recording will continue until the recording state is disabled), but specifies the length of the individually recorded snippets.

When this amount is exceeded, the recorded snippet will be written to disk as a .WAV file with a numerical file identifier. A message (_Notifications::RECORDING_STATE_UPDATED_) is broadcast to the Observers, with the numerical file identifier as its payload. Note the recording process will continue in the background until the recording state is disabled.

The output folder will hold all snippets of the requested amount of buffers * _AudioEngineProps::BUFFER_SIZE_ in length. As all snippets are created in chronological order you can easily merge them into a single .WAV file should you choose to (the recording will be seamless regardless of where one snippet should be separated from the other).

If you want to have the snippets to be a fraction of a minute in duration, you can calculate the the size of a snippet like so:

    ( int ) (( amountOfMinutes * 60000 ) * ( SAMPLE_RATE / 1000 ));

...where float _amountOfMinutes_ describes the amount of minutes each snippet should hold.

We differentiate between _recording_ audio (occurs "live" while the engine is running) and _bouncing_ audio (an "offline" process that can be executed without the engine running). This page will document on how to achieve this either from C++ (using _sequencercontroller.h_) or from Java (using _nl.igorski.audio.lib.MWEngine_).

## Configuring the engine to write audio to the device storage:

Make sure that inside _global.h_ the following definition is uncommented : 

    #define RECORD_TO_DISK

As this ensures that MWEngine will compile with all necessary functions to write audio to the devices storage. Also see [Configuration and initialization](https://github.com/igorski/MWEngine/wiki/Configuration-and-initialization)

## Recording audio on-the-fly

MWEngine allows you to record the output of the engine while the Sequencer is running. What will be recorded is essence the "master bus", in other words: all summed audio channels with effects applied, what you hear is what you get.

### Recording audio output in C++ using SequencerController

    void setRecordingState( bool aRecording, int aMaxBuffers, char* aOutputDirectory )

Given boolean _aRecording_ toggles the recording state while integer _aMaxBuffers_ describes the maximum amount of buffers that each recorded snippet should hold. char* _aOutputDirectory_ describes the absolute path to the output folder to write in (NOTE : this directory must be created prior to invoking this method).

### Recording audio output in Java using the MWEngine class

    void setRecordingState( boolean value, String outputDirectory )

Given boolean _value_ toggles the recording state, String _outputDirectory_ describes the absolute path to the output folder to write in (NOTE : this directory must be created prior to invoking this method). By default the snippets will hold 30 seconds of audio.

## Bouncing audio "offline"

As the engine isn't playing back in this mode, bouncing audio will be as fast as the processor can complete the calculations. When bouncing completes (e.g. when the end of the current loop length has been reached) the _Notifications::BOUNCE_COMPLETE_-notification is broadcast to the Observers.

### In C++ using SequencerController

    void setBounceState( bool aIsBouncing, int aMaxBuffers, char* aOutputDirectory )

Given boolean _ aIsBouncing_ toggles the recording state while integer _aMaxBuffers_ describes the maximum amount of buffers that each recorded snippet should hold. char* _aOutputDirectory_ describes the absolute path to the output folder to write in (NOTE : this directory must be created prior to invoking this method).

### In Java using the MWEngine class

    void setBouncing( boolean value, String outputDirectory )

Given boolean _bouncing_ toggles the recording state, String _outputDirectory_ describes the absolute path to the output folder to write in (NOTE : this directory must be created prior to invoking this method). By default the snippets will hold 30 seconds of audio.

## Further reading

You might also be interested in recording audio coming in from the [device's input channels](https://github.com/igorski/MWEngine/wiki/Recording-audio-from-the-device-inputs).