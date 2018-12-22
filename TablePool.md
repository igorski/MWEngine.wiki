See _<utilities/tablepool.h>_

The TablePool provides a namespace containing static methods to retrieve cached instances of **WaveTable** s. This has the benefit that a wave table only has to be pre-calculated _once_ for a unique waveform type and table length, after which its resource can be cloned when desired. For instance : you can have dozens of instruments each spawning dozens of **SynthEvents** sounding sinewaves, by taking a single pre-calculated WaveTable instance as the input, greatly reducing CPU resources.

### public methods

    void TablePool::getTable( WaveTable* waveTable, int waveformType )

Fills given _waveTable_ with a wave table representing given _waveformType_. Note that _waveformType_ must be a valid value of the **WaveForms**-enumeration (see _global.h_).

This invocation tells the pool to look for the presence of a table for the given _waveformType_, that was rendered at the _tableLength_ of the given _waveTable_. If it existed, the cached table's buffer is _cloned into the given waveTable_. If it didn't exist, the **WaveGenerator** will render the table after which the result is both applied to the given _waveTable_ as well as stored inside the TablePool. Subsequent requests for the same _waveformType_ for tables with the same _tableLength_ omit the generation of the table and simple clone the cached version into _waveTable_.

### "private" properties

    TablePool::std::map<int, WaveTable*> _cachedTables

The map used by the _getTable()_-method to load / store previously created WaveTable instances.