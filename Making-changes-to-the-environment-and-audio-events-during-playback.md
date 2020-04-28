MWEngine not only renders audio live, it is able to make changes to the audio rendering environment while it is running. However, it is important to understand what changes can be performed during playback and which are best left to the setup/teardown phase of the engine.

## Understanding the render thread

When the engine starts, it is running the render callback in its own thread. If you don't allocate/deallocate actors directly from the callbacks linked to the engine's **Observer**s, then you won't impact the rendering threads performance.

So from a performance perspective, you should either setup the engine's environment before starting rendering, or doing so from the main Activity/outside thread. This implies that heavy operations (such as loading large samples into the **SampleManager**) can be done without affecting playback performance _(well, as long as your operations aren't so heavy as to max out the CPU(s))_.

When adding new instruments, processors or events to the engine, these do affect the rendering thread in the sense that you are now accessing a _shared memory space_. When making changes to these while this memory is in use (for instance: because the rendering thread is currently reading from these lists), we must ensure that we are not removing things while they are in use as _computers don't like that and your app will crash_.

So on to the best practices:

### Event addition / removal

Events can be added to and removed from the engine while the Sequencer is running just fine. The Sequencer maintains a locking mechanism to ensure no mutation happens to the events list during a read operation while rendering. You can use the _addToSequencer()/removeFromSequencer()_-methods without consequence. The actual addition/removal happens in the next render iteration (so: a single buffer size away).

Note that events can be pooled. If you don't need a certain event anymore, but might need one of its type later, keep it in a pool and adjust its properties to its new values and add it back into the sequencer as you please.

### Instrument addition / removal

The same as events. Use the _registerInSequencer()/unregisterFromSequencer()_ methods.

## A word on destruction of actors

Destruction is a very apt name to describe a process with scary consequences. The addition/removal methods described above basically determine whether an object can be/can no longer be polled during the rendering process. Destruction means that all resources associated with the object are removed. If this happens while a resource is in use (for instance: the rendering thread reading a sample that is unallocated from outside the render thread) you will experience a violent crash.

As such, deletion of actors should not happen synchronously with the addition/removal sequence as described above. 

This might sound like a potential hassle, but should not be: it is recommended to use pooling and immediately return the actor to the pool. If you intend to use it later on, it is ready to be used and merely needs to be re-added. If you don't intend to use the object, you can use a separate process that clears the pool and calls the destructors (if you're working in Java, see section on garbage collection below).

Also it is good to understand _the cost and use_ of a particular resource. The largest memory allocation in MWEngine goes to individual samples inside the **SampleManager**. Events can reference a registered sample, but they don't own the sample or its allocated memory. As such, deleting a sample from the SampleManager while there are still sequenced events that reference it, is a definite no-no. But if you are sure that all events that referenced said sample have been removed from the sequencer, you are free to delete it from the SampleManager.

### Java and garbage collection

When using MWEngine solely from Java, you can follow the same conventions as you would in a native Java application: keep strong references to Objects for as long as you need them and break the references to make them eligible for garbage collection.

When a Java Object is finalized by the garbage collector, the native layer destructors are called which will free all allocated memory from the native layer. As such you don't need to consciously think about cleaning these up.

### However...

There are cases where you want to free allocated memory directly. While this is generally frowned upon as this should be considered a system controlled process, the garbage collector on newer Android phones is known to take it's time before deciding to free some RAM. At the point it does decide to free memory, it can cause a potential performance hit as it suddenly has to do a lot of work. As such, you may want to free memory directly at the moment your application is idle.

All class instances of MWEngine actors will have a public _delete()_ method. This method calls the native layer destructor and frees all allocated resources instantly. Note that at this moment this Object _no longer exists in the native layer_. It is good practice to assign _null_ to this Object as a mental aid, so you don't risk crashes when a NullPointerException occurs.

Example cleanup routine when disposing of an instrument and all events owned by it:

```
private SampledInstrument instrument;
private BaseProcessor processor; // some processor belonging to instruments processingChain
private Vector<SampleEvent> events;

public void cleanUp() {
    for (SampleEvent event : events) event.delete(); // removes events from instrument
    events.clear(); // clears all Java held references to the events

    SampleManager.flushSamples(); // flush registered sample(s) now no events are left to reference them

    instrument.delete(); // removes instrument from Sequencer and frees it AudioChannel and ProcessingChain
    instrument = null; // it is gone in the native layer, Java should lose its reference as well

    processor.delete(); // previously owned ProcessingChain is gone, we can now free the processors resources
    processor = null; // native layer resource is freed, Java should lose its reference as well
}
```