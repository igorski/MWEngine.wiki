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

Recording is toggled by the methods described below, as soon as recording is disabled, the recorded snippets will be concatenated into a single .wav file saved onto the requested location. When stopping recording, all reserved memory and temporary files will be cleared. Be aware though that during recording snippets must be manually saved onto disk as temporary files (see below).

### Recording audio output in C++ using SequencerController

    void setRecordingState( bool isRecording, int maxBuffers, char* outputFilename )

Given boolean _isRecording_ toggles the recording state while integer _maxBuffers_ describes the maximum amount of buffers that each recorded snippet should hold. char* _outputFilename_ describes the desired filename of the resulting .wav file that will be recorded (NOTE : its directory must be created prior to invoking this method).

### Recording audio output in Java using the MWEngine class

    void setRecordingState( boolean value, String outputFilename )

Given boolean _value_ toggles the recording state, String outputFilename describes the desired filename of the resulting .wav file that will be recorded (NOTE : its directory must be created prior to invoking this method).

## Saving snippets

As soon as a snippet has been recorded, the engine will broadcast _Notifications::RECORDED_SNIPPET_READY_ to the Observers along with the index of the snippet buffer as its payload. The snippet is at this moment held in memory and needs to be written to the device storage to free up memory. There are a maximum of two snippets that can exist in memory at any given time (the secondary snippet buffer is used to continue writing the still recording audio while waiting for the first buffer to be saved onto disk). The snippet at the given buffer index must be written to disk _before the current snippet is full_. Basically initiate the saving as soon as the message has broadcast.

Saving the snippet is not a long-running operation (depending on its size), but it is not desired to do this in the audio render loop as buffer under runs can occur which will lead to stuttering audio. As such, saving the snippet should be a manual action _to be executed in a different thread_.

Once the snippet has been saved onto the device storage (see below), the engine will broadcast _Notifications::RECORDED_SNIPPET_SAVED_ with the number of the snippet as its payload (note: this is _not_ the same as the snippets _buffer index_, this is the index number of the snippet). No further action needs to be taken, the snippets buffer has been unloaded from memory and recording will continue until manually halted / bounce completes. Just keep writing subsequent snippets onto storage as they become available.

### Saving a snippet in C++ using SequencerController

    saveRecordedSnippet( int snippetBufferIndex );

Saves the contents of the DiskWriters buffer at given _snipperBufferIndex_ as a .wav file onto the device's storage. The file will be stored in the same folder as the specified recording output folder (it will be deleted once the recording stops when it is concatenated into the requested output file). By invoking this method the buffer at given index will be flushed to free up memory and to allow subsequent writing upon recording of the next snippet.

### Saving a snippet in Java using MWEngine class

```
    runOnUiThread( new Runnable() {
        public void run() {
            saveRecordedSnippet( int bufferIndex )
        }
    });
```

Same as above. Notice the use of _runOnUiThread()_ as a quick and dirty way to store the snippet without interrupting the audio rendering thread.

## Bouncing audio "offline"

As the engine isn't playing back in this mode, bouncing audio will be as fast as the processor can complete the calculations. When bouncing completes (e.g. when the end of the current loop length has been reached) the and all reserved memory and temporary files will be cleared and the resulting .wav file will be available at the requested output location. Additionally, _Notifications::BOUNCE_COMPLETE_- is broadcast to the Observers.

### In C++ using SequencerController

    void setBounceState( bool isBouncing, int maxBuffers, char* outputFilename )

Given boolean _ isBouncing_ toggles the recording state while integer _maxBuffers_ describes the maximum amount of buffers that each recorded snippet should hold. char* _outputFilename_ describes the desired filename of the resulting .wav file that will be recorded (NOTE : its directory must be created prior to invoking this method).

### In Java using the MWEngine class

    void setBouncing( boolean value, String outputFilename )
    void setBouncing( boolean value, String outputFilename, int maxRecordBuffers )

Given boolean _bouncing_ toggles the recording state, String outputFilename describes the desired filename of the resulting .wav file that will be recorded (NOTE : its directory must be created prior to invoking this method). _maxRecordBuffers_ specified the size of a snippet of audio (in buffer samples). At the end of the bounce, all snippets will be combined in a single file, the purpose of being able to specify snippet size is to allow for less memory to be used while bouncing. The overloaded function will by default define snippets to hold 15 seconds of audio (consumes roughly 2.6 Mb of memory for stereo output at 44.1 kHz).

## Further reading

You might also be interested in recording audio coming in from the [device's input channels](https://github.com/igorski/MWEngine/wiki/Recording-audio-from-the-device-inputs).