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

## Automatic gain control
## Ducker
## EQ (Equalizer)
### Parametric EQ
### Graph EQ
## Voice disguise
## ANC (Noise Cancellation)
## Feedback
## Low/High/Band pass filters
## Delay
## Limitter
## Fader
## Automixer (Prioriity)
## Matrix switcher