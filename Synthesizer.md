See _<generators/synthesizer.h>_

The **Synthesizer** is a built-in renderer for the **SynthInstrument**. Its function is to represent the contents of **BaseAudioEvent**s as audio. It hooks into the SynthInstruments modules (ADSR, Oscillators, Arpeggiator) for its audio sculpting properties.

While the Synthesizer is a complete tool that can be used for instant live audio synthesis, you can also use it draw inspiration from to quickly get your custom synthesis aspirations underway.

## Constructor / destructor

```
Synthesizer( SynthInstrument* instrument, int oscillatorNum )
~Synthesizer()
```

Create/dispose a Synthesizer instance. The given _instrument_ will be used to fetch (both sequenced and live) **AudioEvent**s from for rendering (these events should be of the **BaseSynthEvent** subclass). Given _oscillatorNum_ determines the oscillator index of the Synthesizer instance (each of the instruments oscillators is represented by a unique Synthesizer instance, in other words: _there is one Synthesizer per voice_). These "child Synthesizers" are maintained inside the parent Synthesizer (see _updateProperties()_/_createOscillator()_) and as such each instrument only manages a single Synthesizer instance (the parent is defined by oscillator index 0 as there will always be at least one oscillator).

Upon destruction, all allocated Synthesizer instances for the extra oscillators are disposed.

## Public methods

```
void render( AudioBuffer* outputBuffer, BaseSynthEvent* event )
```

Invoked by given _event_s _mixBuffer()_-method (which in turn is invoked by the **Sequencer** when the event is fit for playback in the current sequence / live playback). The output will be mixed into given _outputBuffer_.

```
void updateProperties()
```

Invoked by the _SynthInstrument_ whenever the oscillator amount changes. This updates the amount of allocated Synthesizers accordingly.

```
void initializeEventProperties( BaseSynthEvent* event, bool initializeBuffers )
```

Invoked by given _event_ whenever the Synthesizers waveform properties change. This can be used to cache properties for certain waveforms (for instance: the _Karplus-Strong_ routine which requires a **RingBuffer**). _initializeBuffers_ can be used to allocate said RingBuffer.

## Protected methods

```
void createOscillator( int index )
void destroyOscillator( int index )
```

Create / destroy an internal child-Synthesizer instance to represent the referenced _SynthInstruments_ oscillator at given _index_.

```
void tuneOscillator( int index, float baseFrequency )
```

Tunes the oscillator at given _index_ around given _baseFrequency_. This takes into account the optional detuning specified by the **OscillatorProperties** for given oscillator.

```
RingBuffer* getRingBuffer( BaseSynthEvent* event, float frequency )
void initKarplusStrong( RingBuffer* ringBuffer )
```

Unique to synthesizing a _Karplus-Strong_-waveform. _getRingBuffer()_ retrieves a RingBuffer for given _event_ at given _frequency_. This leverages the **BufferPool** for performance optimizations. _initKarplusStrong()_ flushes given _ringBuffer_ and fills it up with noise.

