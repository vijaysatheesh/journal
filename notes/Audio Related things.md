---
title: Some terms related to audio
date: 2026-12-11
tags: [audio,dsp,terms]
---

## Phase inverter
Phase inverter is a tool used for inverting an audio waveform. As this will not make that much difference for our ears, this will be a key to cancel out the noise. If you have the original noise and a mixed signal, you can just invert the noise signal and subtract it from the mix. You'll get a noise free audio.

## Attack, Hold, Release
Attack, hold and release are just timings. Attack is the time it take to raise a signal from silence. This will control how fast a signal is raising. For eg: Controlling the attack of a kickdrum, we can adjust how punchy the kick is.

Hold and release are pretty much similiar. Hold is the time of settling a sound and release is the time to drop that sound to silence.
![attack,hold,release](images/attack-hold-release.png)

## Expander and Comp (Compressor)
Both are threshold limitted amplifiers. One amplifies the signal and one decays it. When a signal is above a threshold, the Expander/Compressor will activate. This will multiply or divide with an expansion or compression ratio. This specifies an attack time and a release time. Attack time is the time for it to amplify and release time is to down the amplification. There is no hold time for this.

## Gate
Expanders and compressors will do nothing if the audio is below a certain level. But a gate will cut it down. Allowing us to remove audio from a mix. This is similiar to a compressor but we can also control the hold time that how much time the gate should be open after the attack and before the release.

## Ducker
Ducker is a tool used to lower the volume of one channel when another channel audio is above a threshold. Like the music player fades for notificcation.

## Automatic gain control
This is a feature used to get consistant volume over channels. when the root mean square average of the audio is low, the DSP will increase the gain and if it above the clipping threshold, dsp will reduce the volume. We can set a target audio level. The system will keep the volume at that level steadily.

## EQ (Equalizer)
Equilizer is a tool used to adjust the gain of each frequency components. This is usefull when we want to boost or decay different frequency parts of sound like vocals, instruments etc.

### Graph EQ
Graph EQ is a set of pre-defined values for the frequency. These are sliders that will affect that particular frequncy and some neighbor frequencies with respect to the falloff of the frequency filter. This is widely used in analog systems and low powered digital devices. We can only control the gain. nothing more.

### Parametric EQ
This is where any frequency can be adjusted for any value. ANd the fall off and gain can both be adjusted. Basically we get 3 parameter control. Frequency, gain, and falloff. This is much more complex and to be implemented in dedicated DSPs.

## Pitch and Volume
**Volume** is the loudness of a sound. This is affected by the amplitude of a sound signal. **Pitch** is the tone or dominating frequency of a sound signal. Every frequency in the sound wave contributr to the overall amplitude.

## Voice disguise
As said above, voice disguise is a feature to transfer the amplitude of one frequency to another higher or lower frequency which will make the pitch go higher or lower. Formant shift is the movement of resonant frequency in the sound.

## ANC (Noise Cancellation)
This is a method to catch the noise alone from a different mic, where the noise is dominant, inverting it and cancelling out that noise from the original source. We can specify the range, quiet reference and response time. quiet reference is the decibel at which the noise is considered to be negligent. This will reduce the processing overhead. response time is the time to respond to a noise signal.

## Feedback

## Crossover (Low/High/Band pass filters)
This is a set of frequency filters that can be used in the output. This filter can select the optimal frequencies for outputs. For example, The low frequency part of an audio can be filtered out to be played in a subwoofer. We can also adjust the slop of the filtering or frequency response.

## Delay
As the name, it is simply delay. Used to delay one signal. Usefull when removing echos.

## Limitter
Unlike compressors, the limitter will not affect the signals below it limit, it just clip the signal above it.

## Fader

## Automixer (Prioriity)
## Matrix switcher