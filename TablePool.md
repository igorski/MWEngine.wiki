See _<utilities/tablepool.h>_

The TablePool class provides static methods to retrieve cached instances of **WaveTable**s. This cache provides the benefit that a wave table only has to be pre-calculated _once_ for a unique waveform type and table length, after which its resource can be shared when desired. For instance : you can have dozens of instruments each spawning dozens of **SynthEvents** sounding sinewaves, by taking a single pre-calculated WaveTable instance as the input, greatly reducing both CPU and memory resources.

### public methods

```
WaveTable* TablePool::getTable( std::string tableId )
```

Retrieves the WaveTable registered in the pool under given identifier _tableId_. Returns null pointer if table couldn't be found.

```
bool setTable( WaveTable* waveTable, std::string tableId )
```

Registers given _waveTable_ into the pool under given identifier _tableId_, which can be used to retrieve it (see _getTable()_). Returns true when has been inserted successfully, false when a table under given _tableId_ has already been registered.

```
bool hasTable( std::string tableId )
```

Queries whether a WaveTable has been registered into the pool under given _tableId_.

```
bool removeTable( std::string tableId, bool free )
```

Unregisters the WaveTable registered under given _tableId_ from the pool. Indeed _free_ is true, the WaveTable will also be deleted.

### "private" properties

    TablePool::std::map<std::string, WaveTable*> _cachedTables

The map used by the _getTable()_-method to load / store previously created WaveTable instances.