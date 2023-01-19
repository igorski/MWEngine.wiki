### What we're making

In this example we'll be looking at controlling a synthesizer via an on-screen keyboard using touch events. The synthesizer is _polyphonic_, meaning that multiple notes can sound at the same time. Each key corresponds to a unique note and we'll assume a 13 key keyboard (spanning a full octave from C3 to C4).

We will not go into the details of how the UI is rendered as that can be down to your preference / framework of choice. We'll merely delve into the concepts of mapping touch events to MWEngine events. A down press on a key we will refer to as "_noteOn_" and a release of the key we will refer to as "_noteOff_". The lifetime of a note is thus restricted to the time that a key is held down (excluding the release phase of the synths ADSR properties).

The example assumes your application will be built in Java using the JNI wrappers to interact with the engine (similar to the example activity of this repository). The event frequencies are calculated using the _Pitch_-class provided by MWEngine, though you can use any value / tuning of your liking by supplying a value in Hz.

### Setting up a SynthInstrument

We'll create a single SynthInstrument to play back all keyboard notes:

```java
SynthInstrument instrument = new SynthInstrument();
// use PWM waveform (see enumeration)
instrument.getOscillatorProperties( 0 ).setWaveform( 5 );
ADSR synthEnvelopes = instrument.getAdsr();
// set a positive release envelopes for a smoother fade out on noteOff
synthEnvelopes.setReleaseTime( 0.25f );
```

Now we have a basic single oscillator synthesizer generating pulse width modulated waveforms while applying a subtle release envelope.

### Setting up the SynthEvents

The SynthEvents are the events that will instruct the Synthesizer to play back sound whenever a key is pressed.

We can consider an approach where we create SynthEvents on _noteOn_ and dispose of them on _noteOff_, but with a finite set of keys there is no real need to continuously allocate and deallocate events when we can just pool them upfront and trigger their playback state on noteOn/noteOff accordingly.

#### Approach #1 : creating a pool of 13 notes

```java
Vector<SynthEvent> notes = new Vector<SynthEvent>();
static int BASE_OCTAVE = 3;
static List<String> noteNames = Arrays.asList( "C", "C#", "D", "D#", "E", "F", "F#", "G", "G#", "A", "A#", "B" );
for ( i = 0; i < 13; ++i ) {
    int octave = BASE_OCTAVE + Math.ceil( i / 12 );
    notes.add( new SynthEvent(( float ) Pitch.note( noteNames[ i % 12 ], octave), instrument );
}
```

Now you can map the key by index to the event by its index (e.g. "D" key is the third key so it maps to the event at index 2).

#### Approach #2 : creating a pool restricted to the maximum amount of simultaneous notes

Let's say you want to restrict the polyphony to a max of four simultaneous voices, you can achieve this like so:

```java
Vector<SynthEvent> notes = new Vector<SynthEvent>();
static int MAX_VOICES = 4;
for ( i = 0; i < MAX_VOICES; ++i ) {
    notes.add( new SynthEvent( 440.0f, instrument );
}
```

Now you can create a getter method that retrieves a SynthEvent which will return null when the amount of currently playing notes equals MAX_VOICES. You may notice that all the SynthEvents frequencies are set to A at 440 Hz as a default. This is because in this approach events are not unique to a specific key but assigned when available. As such, when retrieving the note for playback, you can adjust the frequency to the one corresponding to the key using ```synthEvent.setFrequency( valueInHz )``` (inside your _noteOn_ handler).

### Triggering event playback on noteOn/noteOff

Regardless of the approach you took when setting up the SynthEvents, we'll assume the following methods are provided:

* getter _getSynthEventForKeyIndex( int index )_ that returns an appropriate SynthEvent to synthesize the note represented by the key at given _index_
* _getKeyIndexByInteractionEvent( MotionEvent event )_ that retrieves the index of the keyboard key corresponding to the (Motion)Event (maybe you have a unique event per key, or maybe you use a single event for the entire keyboard object and relate the events touch coordinates to the key, etc.)

Your noteOn handler would then look like this :

```java
private boolean noteOn( MotionEvent event ) {
    // custom to your view, get the key index corresponding to the event
    int index = getKeyIndexByInteractionEvent( event );
    // get the synth event
    SynthEvent event = getSynthEventForKeyIndex( index );
    if ( event != null ) {
        event.play(); // let's heard some sweet sound
        return true;  // note playback has started
    }
    return false; // no note (left) to play
}
```

And your noteOff handler:

```java
private boolean noteOff( MotionEvent event ) {
    // custom to your view, get the key index corresponding to the event
    int index = getKeyIndexByInteractionEvent( event );
    // get the synth event
    SynthEvent event = getSynthEventForKeyIndex( index );
    if ( event != null ) {
        event.stop(); // trigger note end (initializes release phase)
    }
    return true; // at this point we know there is no note playing for this event
}
```

There you go, a basic keyboard.

### Using legato / pitch sliders (or mapping notes to touch pointers)

Maybe it would be nice to get a little more fancy. What if your index finger is playing the first C note but you drag it up to F# ? It would be nice to have a glissando / pitch slide. To do this we must apply a little more logic when handling the noteOn/noteOff events:

```java
HashMap<Integer, SynthEvent> fingerMap = new HashMap<Integer, SynthEvent>();

private boolean noteOn( MotionEvent event ) {
    // grab a reference to which finger triggered the event
    int pointerId = event.getActionIndex();
    // get event that is currently playing back for the pointerId
    SynthEvent event = fingerMap.get( pointerId );
    if ( event ) {
         // there is already an event playing for this note
         // when you determine that the event should be playing a new pitch you can do either:
         // 1. piano like approach (kill current note for key and play new note for next key)
         event.stop(); // stop playback of original event
         event = null; // will retrieve next key event in clause below
         // 2. legato approach (change pitch of currently playing note)
         event.setFrequency( frequencyOfNewNoteInHz );
    }
    if ( event == null ) {
        ...retrieval of SynthEvent and playback start as described in original noteOn example
        // map the SynthEvent to the pointerId
        fingerMap.put( pointerId, synthEvent );
    };
    return event != null;
}

private boolean noteOff( MotionEvent event ) {
    // grab a reference to which finger triggered the event
    int pointerId = event.getActionIndex();
    // get event that is currently playing back for the pointerId
    SynthEvent event = fingerMap.get( pointerId );
    if ( event != null ) {
        event.stop(); // halt playback
        fingerMap.remove( pointerId ); // remove from map
    }
}
```