See _utilities/wavewriter.h_.

WaveWriter is a class with static methods allowing you to save the contents of an **AudioBuffer** as a .WAV file on the filesystem.

## Public static methods

    void WaveWriter::bufferToFile( std::string outputFile, AudioBuffer* buffer, int sampleRate );

Save the contents of given _buffer_ as a .WAV file and store it at given (absolute) path _outputFile_ on the Android filesystem. _sampleRate_ should describe the sample rate in Hz, which is likely to be equal to the sample rate of the MWEngine (include _global.h_ and query _AudioEngineProps::SAMPLE_RATE_).