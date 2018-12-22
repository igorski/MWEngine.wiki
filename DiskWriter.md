See _<utilities/diskwriter.h>_

DiskWriter provides a namespace with static methods allowing you to store recorded audio as .WAV files on the filesystem. DiskWriter can buffer fragments and delay the actual writing to disk until these buffers (known as snippets) are full (see [Recording and bouncing engine output](https://github.com/igorski/MWEngine/wiki/Recording-and-bouncing-engine-output)).

## Public static methods

```
void prepare( std::string outputFilename, int chunkSize, int amountOfChannels )
```

Prepare for a new recording. Recordings can consist of multiple iterations (snippets), each of given _chunkSize_ in buffer size. A recording can use a maximum of two snippet buffers during its lifetime. Whenever a snippet buffer is full, it should be written to disk and flushed so it can be used when the other buffer has filled up. As such you can reuse the two buffers continuously during a recording (e.g. until _finish()_ is called). Ideally _chunkSize_ is a multiple of the buffer size of the buffers provided to _appendBuffer()_.

_amountOfChannels_ specifies the channel amount of the recorded snippet (usually equal to _AudioEngineProps::OUTPUT_CHANNELS_ when recording the engine output, or equal to amount _AudioEngineProps::INPUT_CHANNELS_ when recording from the device inputs).

```
void finish()
```

Completes a recording. This will combine all files that have been written to temporary storage (listed in the _outputFiles_-vector) into a single .WAV file defined by _outputFilename_ in the _prepare()_ method. Upon completion, all temporary files will be deleted from storage and allocated buffer memory is freed. When writing the single file, each snippet is read and removed prior to writing its contents into the target file, this ensures that no extra storage space is required during this process.

```
void prepareSnippet()
```

Invoked by _prepare()_ as well as the engine during recording/bouncing whenever a snippet has filled its buffer completely (by querying _bufferFull()_). This method will prepare the next snippet to continue recording audio into. When this is invoked, you can proceed to save the full snippet buffer onto disk as a temporary file so its contents can be freed for memory. This saving should happen in a separate thread to prevent buffer under runs from occurring while the engine continues to render audio while recording large fragments. Saving should however complete before the next snippet has filled its complete buffer to prevent data loss. _In other words: do not call this method in succession without having called _writeBufferToFile()_ in between_.

```
void appendBuffer( AudioBuffer* aBuffer )
void appendBuffer( float* aBuffer, int aBufferSize, int amountOfChannels )
```

Appends the contents of given AudioBuffer into the current snippets buffer.

```
bool bufferFull()
```

Queries whether the current snippet buffer is full. If so, _prepareSnippet()_ should be invoked so the other snippet buffer can be used to continue writing into (e.g. becomes the "current" buffer) while the filled snippet buffer can be saved onto disk in the meantime.

```
void writeBufferToFile( int bufferIndex, bool broadcastUpdate )
```

Writes the contents of the snippet buffer specified by _bufferIndex_ onto disk as a temporary file. If this is invoked on a buffer that has not been filled completely, it will only write the written contents (and thus omit writing silence). This also frees memory allocated to the buffer (via _flushOutput()_). _broadcastUpdate_ specifies whether to broadcast _Notifications::RECORDED_SNIPPET_SAVED_ along with the index of the saved snippet (this is not the buffer index, but the index number of the amount of snippets rendered in chronological order). The temporary file path and size are saved in the _outputFiles_ vector.

```
flushOutput( int bufferIndex )
```

Clears the snippet buffer at given _bufferIndex_ and frees allocated memory.

## Public static properties

```
int currentBufferIndex
```

Index of the snippet buffer currently in use for the recording.