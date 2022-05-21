## Configuring the engine for recording audio from the devices input(s):

In order to record audio from the device input (either attached sound module or the internal microphone), you first need to compile the engine to be able to record audio by making sure the following definition inside _global.h_ is uncommented:

```
#define RECORD_DEVICE_INPUT
```

Also be aware of the [required permissions](https://github.com/igorski/MWEngine/wiki/Configuration-and-initialization) that need to be defined within the applications manifest.

## Configuring the engine to write audio to the device storage:

In case you also wish to write the incoming audio onto the device storage, make sure to uncomment the following line as well:

```
#define RECORD_TO_DISK
```

Once more taking heed of the required permission necessary to access the file system.

## An AudioChannel for audio input

A dedicated **AudioChannel** is available to process the incoming audio. It is available in C++ as property _AudioEngine::inputChannel_ or through Java via _MWEngineInstance.getInputChannel()_.

The benefit of having an AudioChannel for the input is that this allows you to use all the properties associated with an AudioChannel, such as volume, pan and its **ProcessingChain** on your incoming audio stream. This means you can apply effects in real time while recording.

Also be aware of the benefit of muting the input channel (or lowering its volume). When the audio is recorded from the device's microphone and no headphones are plugged in, this is an open invitation for getting a feedback loop. By having a positive value for the input channels volume, you allow live monitoring of the input as it is being recorded.

## Recording incoming audio

To record the incoming audio simply toggle the boolean value to monitor the input channels input (keep in mind the volume setting of the inputs AudioChannel, as described above). The input will be audible regardless of the Sequencer running or not.

### In C++

```c++
AudioEngine::recordDeviceInput = boolean;
```

### In Java using the MWEngine class

```java
MWEngine.recordInput( boolean );
```

## Recording incoming audio onto device storage

MWEngine allows you to record the incoming audio from the Android device, while the Sequencer is running. When recording incoming audio from the Android device, the pre mix of the input AudioChannel is written to disk, which means audio is written _with the ProcessingChains effects applied, but without the volume_ (the reason being that it might be more convenient to record audio without live monitoring to prevent feedback from occurring). This means that you can record while other instruments are playing, without recording the output of those instruments. 

Also consult the page on [Recording and bouncing engine output](https://github.com/igorski/MWEngine/wiki/Recording-and-bouncing-engine-output) for further information.

### Recording incoming audio in C++ using SequencerController

```c++
void setRecordingFromDeviceState( bool record, int maxBuffers, char* outputFileName, bool skipProcessing );
```

Given boolean _record_ toggles the recording state, integer _maxBuffers_ describes the maximum amount of buffers that each recorded snippet should hold. String _outputFileName_ describes the desired filename of the .wav-file that will be recorded (NOTE : its directory must be created prior to invoking this method). When the input channels ProcessingChain contains effects, boolean _skipProcessing_ can be used to determine whether to omit the processing prior to writing the input to the file (thus recording the dry "pre-mix" buffer). When set to false, the input plus applied effects ("post-mix") are written to a file.

### Recording incoming audio in Java using the MWEngine class

```java
MWEngine.startInputRecording( String outputFileName, boolean skipProcessing );
MWEngine.stopInputRecording();
```

As with the C++ version, the directory for given _outputFileName_ should exist prior to invoking this method.