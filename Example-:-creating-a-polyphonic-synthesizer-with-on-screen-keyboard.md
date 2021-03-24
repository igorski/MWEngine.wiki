### What we're making

In this example we'll be looking at controlling a synthesizer via an on-screen keyboard using touch events. The synthesizer is _polyphonic_, meaning that multiple notes can sound at the same time. Each key corresponds to a unique note and it's possible to create legato effects by dragging a single finger over the entire keyboard. We'll assume a 13 key keyboard spanning a full octave from C to C.

We will not go into the details of how the UI is rendered as that can be down to your preference / framework of choice. We'll merely delve into the concepts of mapping touch events to MWEngine events. A down press on a key we will refer to as "_noteOn_" and a release of the key we will refer to as "_noteOff_". The lifetime of a note is thus restricted to the time that a key is held down (excluding the release phase of the synths ADSR values).

The example assumes your application will be built in Java using the JNI wrappers to interact with the engine (similar to the example activity of this repository). The event frequencies are calculated using the _Pitch.java_ class available in the repository, though you can use any value / tuning of your liking by supplying a value in Hz.

### Setting up a SynthInstrument

We'll create a single SynthInstrument to play back all keyboard note events:

```
SynthInstrument instrument = new SynthInstrument();
// use PWM waveform (see enumeration)
instrument.getOscillatorProperties( 0 ).setWaveform( 5 );
ADSR synthEnvelopes = instrument.getAdsr();
// set a positive release envelopes for a smoother fade out on noteOff
synthEnvelopes.setReleaseTime( 0.25f );
```

now we have an instrument that plays back waves with modulated pulse width and with a smooth release envelope.

### Setting up the SynthEvents

We can consider an approach where we create SynthEvents on noteOn and dispose off them on noteOff but with only 13 keys there is no real need to continuously allocate events when we can just pool them up front and trigger their playback state on noteOn/noteOff accordingly.

#### Example 1 : creating a pool of 13 notes

```
Vector<SynthEvent> notes = new Vector<SynthEvent>();
static int BASE_OCTAVE = 3;
static List<String> noteNames = Arrays.asList( "C", "C#", "D", "D#", "E", "F", "F#", "G", "G#", "A", "A#", "B" );
for ( i = 0; i < 13; ++i ) {
    int octave = BASE_OCTAVE + Math.ceil( i / 12 );
    notes.add( new SynthEvent(( float ) Pitch.note( noteNames[ i % 12 ], octave), instrument );
}
```

Now you can map the key by index to the event by its index (e.g. "D" key is third key so it maps to the event at index 2).

#### Example 2 : creating a pool restricted to the max amount of simultaneous notes

Let's say you want to restrict the polyphony to a max of four simultaneous voices, you can do so:

```
Vector<SynthEvent> notes = new Vector<SynthEvent>();
static int MAX_VOICES = 4;
for ( i = 0; i < MAX_VOICES; ++i ) {
    notes.add( new SynthEvent( 440.0f, instrument );
}
```

Now you can create a getter method that retrieves a SynthEvent which will return null when the amount of currently playing notes equals MAX_VOICES. You may notice that all the SynthEvents notes are set to A at 440 Hz. When retrieving the note you can adjust the frequency to the one corresponding to the key using ```synthEvent.setFrequency( valueInHz )```