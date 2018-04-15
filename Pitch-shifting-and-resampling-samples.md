When using MWEngine to work with sample based contents it helps to be aware of the topics listed below.

Also see [SampleEvents](https://github.com/igorski/MWEngine/wiki/SampleEvent), [SampleManager](https://github.com/igorski/MWEngine/wiki/SampleManager) and _SampledInstrument_.

## resampling

Not every Android device has the same properties, there's a large range that has _44.1 kHz_ as the systems optimal system rate while there is also a large range that uses _48 kHz_ instead. Not a problem for MWEngine as it can be [configured to run at any sample rate](https://github.com/igorski/MWEngine/wiki/Configuration-and-initialization).

The problem arises when working with samples. When playing back a sample whose recorded sample rate is unequal to the engine's playback rate, you will experience a pitch shift and stretch when playing back the sample. For instance: that wonderful snare drum you've been using for the past 20 years, you know the one: recorded at 22 kHz ? That will play back at twice the speed and an octave higher when running on a device at 44.1 kHz. Not quite the same impact.

There are different ways to tackle this problem:

1. You can bundle the same sample in multiple sample rates, e.g. providing your great snare drum in both 44.1 and 48 kHz flavours. This comes at the expense of increasing the size of your applications resources.

2. You can use on-the-fly "resampling" using linear interpolation. **SampleEvents** have an overloaded function _setSample()_ where you can specifically specify the original sample rate of the sample.

If you use:

    setSample( AudioBuffer* buffer )

The SampleEvent will render its contents at the sample rate of the engine (in other words: with pitch shift and altered duration when the sample's original sample rate is unequal to that of the engine).

If you use:

    setSample( AudioBuffer* buffer, unsigned int sampleRate )

where _sampleRate_ specifies the original sample rate of the sample, then the engine will adjust the playback rate of the sample (see _SampleEvent.setPlaybackRate()_) in order for it to play back at the original pitch and speed.

The downside here is that this can come at the expense of fidelity: for more extreme differences, the result can have audible aliasing artifacts, though minor filtering is applied to make up for this (note that this also depends on the source material). It's a matter of experimentation to see what is the best trade off: minimizing application resources or increasing fidelity.

## pitch shifting individual SampleEvents

Fast (as in: easy on the CPU) pitch shifting is achieved by using linear interpolation, as offered by _SampleEvent.setPlaybackRate()_.

This is the same as the "resampling" method mentioned above, except that we are now abusing it for a different use case: instead of correcting an incompatible sample rate to the desired end result, we are now forcefully adjusting playback rates to achieve different pitches.

By increasing the playback rate above _1.f_, you're shifting the pitch up (and shortening the total sample duration), vice versa by decreasing the playback rate below _1.f_ you're shifting the pitch down (and increasing the total sample duration).

The use case here is for those that are limited in the amount of samples they can both pack in the applications resource folder, as well as store in RAM in the [SampleManager](https://github.com/igorski/MWEngine/wiki/SampleManager). Instead of having 12 samples for a full octave's worth, you could consider having only _one sample_ and pitch shifting the note up or down to span a full octave.

Depending on the source content, the resulting fidelity can be quite adequate (Akai MPC's actually did the same without anyone batting an eyelid). Additionally, you can experiment with different options, for instance:

 * having several samples within an octave, e.g.: one sample for "C", another one for "D#", another for "F#" and choosing the nearest available sample and shift that one up/down accordingly
 * having a sample in the center of the octave (e.g. "F#3" which can be shifted down by six semitones to reach C3, and shifted up by six semitones to reach C4)

In order to determine that appropriate playback rate to achieving a musical pitch shift, you can use the static helpers in **SampleUtility** :

    pitchShift( SampleEvent* sampleEvent, float semitones )

Where given _sampleEvent_'s playback rate will be adjusted accordingly to meet the shift specified in given _semitones_ (can be both positive and negative). Note: in case given _sampleEvents_ playback rate is adjusted to accommodate for a difference in its original sample rate and the engine's sample rate (see "resampling"), this required rate shift will be kept and applied accordingly with the desired pitch shift.

Using the above, you are able to reuse the same single sample (stored in the [SampleManager](https://github.com/igorski/MWEngine/wiki/SampleManager)) across different _SampleEvents_. Each individual SampleEvent can be tuned to your needs (e.g. if you have on screen piano keyboard layout, you can translate the key presses to the creation/enqueuing of existing SampleEvents, and applying their pitch shift relative to the pressed key's offset to the base key (belonging to the samples natural pitch). 

## pitch shifter processor

MWEngine also comes with a _PitchShifter_ **Processor** which can pitch shift incoming audio on the fly. This PitchShifter (based off work by _S.M. Bernsee_) provides better anti aliasing options and is thus of higher fidelity than using mere linear interpolation. Additionally, it will keep the original audio's duration intact (whereas linear interpolation alters the duration in order to achieve its pitch shift).

However, it requires more resources from your CPU. The use case for this processor is that the effect should be used on an instruments **AudioChannel** instead of on single events.