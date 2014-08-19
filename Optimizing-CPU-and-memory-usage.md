While mobile devices are getting more and more powerful with increased memory size and processing power, you can't expect your audience to all own the latest and baddest one. The following pointers are strongly encouraged for optimizing your engine, though it can be argued that it is always good practice to minimize overhead, regardless of how luxurious the environments capabilities are!

## object pooling

Pre-initialize objects whose initialization is expensive and keep them ready in a pool. If a object is required, it is retrieved from the pool and its properties updated accordingly to fit the new usage context. After the object usage has run its course, it is returned to the pool instead of destroyed. On the Java side of things, this is especially convenient as it avoids the hit of the garbage collector, though in MikroWave Java is only used for rendering the graphics and application logic, not for audio output.

## caching

If throughout your program you need a value - which is calculated at runtime - and the value remains constant ( either throughout the entire program lifetime or for n iterations ), do not keep recalculating it. For instance, each time a single A note that lasts for a full quaver of a measure is sequenced for output, only have the instrument render the corresponding audio buffer once, and keep the buffer intact for subsequent triggers. Only invalidate the cached buffer when the properties of its environment have changed. Another example is the drum machine, where each different part of the "drum kit" has a single, distinct sound. Render the sound only once, and use pointer arithmetic to have similar events point to the original buffer, this prevents allocating memory to hold the exact same value present elsewhere in memory.

## memory allocations / deallocations in output thread

Initialize all used objects and variables outside of the engines thread loop, and dispose of them outside of the thread.

## do work in advance

Keeping the previous suggestion of memory (de)allocation in mind, you can use parallel threads to prepare objects which will eventually end up in the engines output thread. For instance : if a sequence has four measures and the sequencer is currently playing the second measure, you can pre-cache the buffers of the audio events present in the third measure.