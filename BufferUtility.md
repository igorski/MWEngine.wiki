_<utilities/bufferutility.h>_

Utility to provide several time related calculations where musical concepts are translated into buffer units and vice versa.

## Public static methods

### Size calculation

```
int bufferToMilliseconds( int bufferSize, int sampleRate )
```

Returns the time in milliseconds a buffer of given _bufferSize_ lasts for given _sampleRate_.

```
int millisecondsToBuffer( int milliSeconds, int sampleRate )
```

The reverse of _bufferToMilliseconds_. Calculates the required buffer size to represent given _milliSeconds_ at given _sampleRate_.

```
float bufferToSeconds( int bufferSize, int sampleRate )
```

Returns the time in seconds a buffer of given _bufferSize_ lasts for given _sampleRate_.

```
int secondsToBuffer( float seconds, int sampleRate )
```

The reverse of _bufferToSeconds_. Calculates the required buffer size to represent given _seconds_ at given _sampleRate_.

```
int getBitRate( int sampleRate, int bitDepth, int channels )
```

Returns the bit rate for an audio stream at given _sampleRate_, _bitDepth_ and channel amount.

```
int calculateBufferLength( SAMPLE_RATE minRate )
```

Calculates the amount of samples a single cycle of a waveform will require at given _minRate_ (in Hertz), for the current engine sample rate.

```
int calculateBufferLength( int milliSeconds );
```

Calculates the amount of samples necessary to represent given time in _milliSeconds_, for the current engine sample rate.

```
int calculateSamplesPerBeatDivision( int sampleRate, double tempo, int subdivision )
```

Calculates the amount of samples necessary to render audio at the duration of requested _subdivision_ at the current _sampleRate_ and _tempo_, where _subdivision_ is a number by which to divide a measure (e.g. 1 = full meausure, 2 = half measure, 4 = quaver, 8 = eight note, etc.)

```
int getSamplesPerBeat( int sampleRate, double tempo )
```

Calculates the amount of samples necessary to render audio lasting a single beat for the given _tempo_ at the given _sampleRate_.

```
getSamplesPerBar( int sampleRate, double tempo, int beatAmount, int beatUnit )
```

Calculates the amount of samples necessary to render audio lasting a single measure for the given _tempo_ at the given _sampleRate_.

### Beat calculation

```
double getBPMbyLength( double length, int amountOfBars )
```

When given _length_ represents a length in milliseconds and _amountOfBars_ represents the known amount of measures the snippet represents, the resulting value is the tempo in BPM.

```
double getBPMbySamples( int length, int amountOfBars, int sampleRate )
```

The same as _getBPMbyLength()_ except that given _length_ represents the size of a buffer in samples and _sampleRate_ the known sampe rate of the snippet.

### Buffer generation

```
std::vector<SAMPLE_TYPE*>* createSampleBuffers( int amountOfChannels, int bufferSize )
```

Returns a vector of given _amountOfChannels_ in size, containing silent audio buffers at given _bufferSize_ in length.

```
SAMPLE_TYPE* generateSilentBuffer( int bufferSize )
```

Creates a silent audio (0.0f) buffer at given _bufferSize_ in length.

```
void bufferToFile( const char* fileName, SAMPLE_TYPE* buffer, int bufferLength )
```

Writes the contents of given _buffer_ onto storage under given _fileName_. The result is a comma separated list of _SAMPLE_TYPE_ values.