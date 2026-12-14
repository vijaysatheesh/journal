---
title: Some terms related to audio
date: 2026-12-11
tags: [audio,dsp,terms]
---

# Audio DSP Notes
 
A quick reference for the common processing blocks in an audio DSP.
 
**Contents:** [Basics](#basics) · [Dynamics](#dynamics-processing) · [Tone and frequency](#tone-and-frequency) · [Noise, echo and feedback](#noise-echo-and-feedback) · [Time, level and routing](#time-level-and-routing)
 
---
 
## Basics
 
### Pitch and Volume
 
- **Volume (loudness)** is how loud a sound seems. It depends mainly on the amplitude of the signal, but also on frequency, because our ears are more sensitive to some frequencies (roughly 2–5 kHz) than others.
- **Pitch** is how high or low a sound seems. It usually follows the **fundamental frequency**, which is not always the strongest frequency in the signal.
 
Signal levels are measured in **decibels (dB)**. In digital audio, **0 dBFS** is the highest level that can be represented. Anything pushed beyond it clips.
 
### Phase (Polarity) Inverter
 
A phase inverter flips the waveform upside down: positive samples become negative and vice versa. On its own this usually sounds no different, but **adding** an inverted signal to the original cancels it.
 
So if you have the exact noise signal and a mix containing it, you can invert the noise and add it to the mix (the same as subtracting the original noise) to get clean audio.
 
> **Limitation:** cancellation is only complete if the two copies match in level and timing. A small delay or filtering difference leaves some noise behind.
 
### Attack, Hold and Release
 
These are timing controls used by gates, compressors and other processors, and in sound synthesis.
 
| Control | Meaning |
|---|---|
| **Attack** | How quickly the level or gain change takes effect |
| **Hold** | How long that state is maintained before release begins |
| **Release** | How quickly it returns to where it was |
 
For example, a slower compressor attack on a kick drum lets the initial hit through before the level is reduced, making the kick sound punchier.
 
![Attack, hold and release](images/attack-hold-release.png)
 
---
 
## Dynamics Processing
 
These blocks change the gain automatically, based on the signal level.
 
### Compressor
 
Reduces the level of signals **above** a threshold, narrowing the gap between loud and quiet parts (the dynamic range).
 
- **Threshold:** level where compression starts
- **Ratio:** how strongly the excess is reduced
- **Attack / Release:** how quickly gain reduction is applied and removed
- **Knee:** how gradually compression sets in around the threshold
- **Make-up gain:** boosts the output to recover lost loudness
 
*Example:* with a −20 dB threshold and a 4:1 ratio, a −8 dB input (12 dB over) comes out at −17 dB (3 dB over).
 
### Limiter
 
A compressor with a very high ratio (10:1 up to ∞:1) and a fast attack. It leaves signals below the limit alone and stops peaks from going above it, protecting speakers and preventing clipping.
 
A limiter is not the same as a **clipper**. A limiter turns the gain down, while a clipper chops off the tops of the waveform and causes distortion.
 
### Expander
 
Widens the dynamic range. The common type, a **downward expander**, makes signals **below** the threshold even quieter. (An *upward* expander makes signals above the threshold louder.)
 
*Example:* with a −40 dB threshold and a 1:2 ratio, a −50 dB input (10 dB under) comes out at −60 dB (20 dB under).
 
### Noise Gate
 
Essentially an extreme downward expander. When the signal falls below the threshold, the gate "closes" and mutes it or cuts it by a set amount (the **range**).
 
- **Attack:** how quickly the gate opens
- **Hold:** minimum time it stays open, which stops rapid chattering
- **Release:** how quickly it closes
 
### Ducker
 
Lowers one channel when the signal on **another** channel (the sidechain) goes above a threshold. For example, music fades down when a notification or announcement plays.
 
Main controls: threshold, depth (how much to lower), attack, hold and release.
 
### Automatic Gain Control (AGC)
 
Keeps the level consistent, for instance between a quiet talker and a loud one. It measures the average (RMS) level, raises the gain when it is below the **target level** and lowers it when above.
 
- AGC normally works slowly, so natural dynamics are kept.
- Set a **maximum gain** and a silence threshold so it doesn't boost background noise during pauses.
- AGC is not peak protection. Use a limiter for that.
 
---
 
## Tone and Frequency
 
### Equalizer (EQ)
 
Adjusts the gain of different frequency ranges, for example to bring out vocals or reduce boominess.
 
| | Graphic EQ | Parametric EQ |
|---|---|---|
| Frequencies | Fixed bands | Adjustable |
| Controls per band | Gain | Frequency, gain, Q (bandwidth) |
| Ease of use | Simple and visual | Needs more understanding |
| Best for | Broad, quick shaping | Precise correction |
 
- **Graphic EQ:** a row of sliders, each affecting its own frequency and, to a lesser degree, its neighbours.
- **Parametric EQ:** a high **Q** gives a narrow, precise adjustment and a low Q a broad, gentle one. Digitally, each band is usually one biquad filter.
 
### Crossover (Low-, High- and Band-pass Filters)
 
Splits audio into frequency ranges so that each speaker receives only what it can reproduce well.
 
| Filter | Passes | Typical destination |
|---|---|---|
| Low-pass | Below the cutoff | Subwoofer |
| Band-pass | Between two cutoffs | Mid-range driver |
| High-pass | Above the cutoff | Tweeter |
 
The **slope** sets how sharply frequencies are cut beyond the cutoff, such as 12, 24 or 48 dB per octave. **Linkwitz-Riley** filters are a common choice because their outputs sum to a flat level.
 
### Voice Disguise
 
Changes how a voice sounds, using two main controls:
 
- **Pitch shift:** moves the frequencies up or down, making the voice higher or lower.
- **Formant shift:** moves the resonances created by the vocal tract, changing the apparent size or character of the speaker.
 
Shifting pitch while leaving formants in place sounds more natural. Shifting both together gives the "chipmunk" or "giant" effect.
 
---
 
## Noise, Echo and Feedback
 
### Noise Cancellation (ANC)
 
Uses a separate **reference microphone**, placed where the noise is dominant, to pick up the noise. An adaptive filter estimates how that noise appears in the main signal and subtracts it. Simple inversion is not enough, because the noise reaches the two microphones differently.
 
Typical settings (names vary between products):
 
- **Range:** how much cancellation is applied
- **Quiet reference:** reference level below which noise is treated as negligible, saving processing
- **Response time:** how quickly the system adapts to changes
 
> Strictly, **Active Noise Control** (as in headphones) plays anti-noise through a speaker so it cancels in the air. Cleaning up a microphone signal is often called **noise cancellation** or **noise reduction**.
 
### Acoustic Echo Cancellation (AEC)
 
Used in calls and conferencing. It takes the signal sent to the loudspeaker as a reference and removes its echo from the microphone signal, so the far end does not hear itself.
 
### Feedback
 
Feedback is the howling or ringing that occurs when a microphone picks up its own amplified sound from a speaker, forming a loop that keeps building.
 
**Ways to prevent it:**
 
- Keep microphones behind the speakers and close to the sound source
- Reduce gain
- Cut problem frequencies with narrow notch filters
- Use a **feedback suppressor**, which detects ringing frequencies and notches them automatically
 
---
 
## Time, Level and Routing
 
### Delay
 
Holds a signal back by a set time. Its main use is **time alignment**, so that sound from speakers at different distances arrives together. Sound travels about 343 m/s, so each metre is roughly 2.9 ms.
 
Delay does not remove echoes by itself. That is the job of AEC.
 
### Fader
 
A manual level control for a channel or output, usually marked in dB. **0 dB (unity)** leaves the level unchanged.
 
### Automixer (Priority)
 
Manages several microphones automatically, turning up those in use and turning down the rest. This reduces noise, room echo and feedback risk.
 
- **Gated:** opens only the active microphones
- **Gain sharing:** divides a fixed total gain between channels according to their levels
- **Priority:** lets chosen channels, such as a chairperson's microphone, override or duck the others
 
### Matrix Switcher (Matrix Mixer)
 
Routes any input to any output. It is usually shown as a grid with inputs on one side and outputs on the other. A *switcher* connects or disconnects each crosspoint, while a *matrix mixer* also sets the level at each one.
 
