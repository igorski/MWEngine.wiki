See _<modules/arpeggiator.h>_

The Arpeggiator module can be used to sequence the shifting of the base frequency of any given note (as represented by an instance of **BaseSynthEvent**) during its lifetime. Arpeggiator is a submodule of the **Synthesizer** generator.

The Arpeggiator maintains a list of semitone pitch shifts, which it will cycle through at a fixed step interval. Whenever the end of the list is reached, the Arpeggiator will read again from the beginning of the list.

## Public methods

```
int getStepSize()
void setStepSize( int value )
```

The step size determines at what frequency the arpeggiator should proceed to the next note. This is defined in samples. To shift the step on every quarter note, you can calculate the sample amount as such:

    ( sample Rate in Hz * 60 seconds ) / tempo

Which for a sequence running at 120 BPM at a 44.1 kHz sample rate is: _(( 44100 * 60 ) / 120 ) ==_ 22050 samples.
