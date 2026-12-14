# Acoustic Doppler Geolocation

**Status: every result on this page comes from synthetic data.** Synthetic audio, synthetic flight paths, a known true position.
Nothing here has been tested on a real recording. The accuracy figures below are an upper bound under ideal conditions, not what to expect in practice.

## 1. In one sentence

Given a mono recording in which propeller aircraft are heard flying past, and the ADS-B tracks of those aircraft, estimate where the recording was made (the microphone position), along with each aircraft's speed, closest slant range and time of closest approach.

| | |
|---|---|
| Input | Mono audio; ADS-B tracks (position, velocity, time) of the aircraft that flew past |
| Output: position | Horizontal position of the microphone, and the time the recording started |
| Output: per flyover | Aircraft speed, slant range at closest approach, time the closest approach was heard, source frequency of the propeller tone |
| Not output | The aircraft's direction. A single microphone's Doppler curve carries no direction information; the direction of the track comes from ADS-B |

One microphone is used.

## 2. How it works

### Doppler shift

When a source moves with radial velocity $`v_r`$ (positive when receding) relative to a stationary listener, the frequency heard is

```math
f = \frac{f_0}{1 + v_r / c}
```

where $`f_0`$ is the source's own frequency and $`c`$ is the speed of sound. The detail that matters: the frequency heard at a given moment depends on the aircraft's radial velocity **when it emitted that sound**, not when the sound is heard. Emission time $`t_e`$ and reception time $`t`$ are related by

```math
t = t_e + \frac{r(t_e)}{c}
```

with $`r`$ the distance from aircraft to microphone at emission. With the aircraft a few kilometres away this delay is several seconds, and it cannot be treated as a constant.

### What one curve tells you

Assume the aircraft flies straight at constant speed $`v`$, passing the microphone at a closest slant range $`d`$. The frequency traces an S-shaped curve from high to low, fixed by four quantities:

| Quantity | Where it is read off the curve |
|---|---|
| Speed $`v`$ | The asymptotic frequencies at either end, $`f_+`$ (approaching) and $`f_-`$ (receding): $`v = c\,(f_+ - f_-)/(f_+ + f_-)`$ |
| Source frequency $`f_0`$ | The harmonic mean of the two asymptotes: $`f_0 = 2 f_+ f_- / (f_+ + f_-)`$ |
| Closest slant range $`d`$ | The slope at the middle of the curve: $`d = f_0 v^2 / (c\,\lvert \mathrm{d}f/\mathrm{d}t \rvert)`$ |
| Time of closest approach | The time of the middle of the curve, minus the propagation delay $`d/c`$ |

Speed sets how far the frequency drops in total; slant range sets how quickly it drops.

Two things a single curve cannot give: the aircraft's height (only the slant range, so "directly overhead and higher" is indistinguishable from "lower but off to one side"), and which way the aircraft was flying.

### From curves to a position

The position is not inverted from the curve directly. It works the other way round:

1. For each candidate position, use the ADS-B track to compute the frequency curve a microphone there would have heard. This uses the real track, turns and speed changes included, with the emission-time correction.
2. Compare the computed curve with the one extracted from the recording. The smaller the difference, the more likely the position.
3. Two flyovers share one unknown recording start time, so the time offset between the two curves is locked by the flight geometry. That lock is the main source of constraint.

The source frequency $`f_0`$ of each flyover is unknown, but for a given position and start time it has a closed-form optimum and needs no search. Only three unknowns are searched: east position, north position, recording start time.

Derivations and the formula with wind are in the [technical notes](docs/technical-notes.md).

## 3. Processing pipeline

```mermaid
flowchart TD
    A["Recording (WAV)"] --> B["Pre-processing<br/>mix to mono, resample to 1200 Hz"]
    B --> C["Time-frequency analysis<br/>short-time Fourier transform: 1.5 s Hann window, 0.25 s hop, 4x zero-padding"]
    C --> D["Background normalisation<br/>each frequency divided by its own background, each frame by its median"]
    D --> E["Harmonic stacking<br/>average of the fundamental and the 2nd and 3rd harmonics"]
    E --> F["Event detection<br/>threshold calibrated on pure noise through the same chain"]
    F --> G["Frequency-curve extraction<br/>one curve at a time, grown outwards from the loudest moment along a Doppler curve"]
    G --> H["Straight-line model fit<br/>speed, closest slant range, time of closest approach, source frequency"]
    ADSB[("ADS-B tracks<br/>position, velocity, time")] --> J
    G --> J["Comparison with the forward model<br/>250 m grid search, then continuous refinement"]
    H --> J
    J --> K["Microphone position, recording start time, confidence region"]
```

On "denoising": the pipeline has no noise-reduction filter in the usual sense. What does the work is the background normalisation, which divides out steady background (mains hum, distant traffic, microphone colouration) and broadband bursts (wind noise, a passing car), leaving the narrow tones that slide over time.

## 4. Results

All four figures come from one fixed synthetic scenario: two propeller aircraft pass one after the other, with the tone about 6 dB below the broadband noise during its loudest 10 seconds.

**Spectrogram.** The propeller tone of one flyover with its 2nd and 3rd harmonics, falling in pitch as the aircraft passes.

![Spectrogram of one flyover](figures/spectrogram.png)

**Fitted curve against measured frequency.** Blue points are the frequencies extracted from the spectrogram; the orange line is the model curve at the estimated position. The lower row is their difference, with RMS values of 0.12 Hz and 0.18 Hz.

![Extracted frequency and model curve](figures/fit.png)

**Estimated against true position.** Left: the two flight paths and the microphone. Right: a close-up in metres. The estimate is 13 m from the true position.

![Estimated and true position](figures/position.png)

This is a sketch in relative coordinates, not a map: the synthetic scenario has no real latitude or longitude. No results on a real map are shown on this page.

## 5. Accuracy

### How many tests

| Test | Count | Notes |
|---|---|---|
| Real recordings | **0** | Not done; this page contains no real-world measurements |
| Synthetic random scenarios | 200 | Gap between the two flyovers random between 60 and 1800 s |
| Synthetic random scenarios, short gaps | 150 | Gap 60 to 260 s, so the two flyovers overlap in time |
| Synthetic fixed scenario | 3 | Same scenario, three different noise realisations |

### Error on synthetic data

All 200 random scenarios were located. In each scenario the following are random: the gap between the flyovers, headings, speeds, heights, lateral offsets, turning and acceleration, tone frequencies, loudness, wind and temperature; the recorder's sample clock also runs at a randomly wrong rate. The tracks used for locating are degraded to ADS-B-level accuracy.

| Condition | Median error | 90 % of scenarios within | Worst |
|---|---|---|---|
| Temperature and wind known | 9.1 m | 38.9 m | 577 m |
| No weather data (15 °C and calm assumed) | 91.9 m | 310.6 m | 6161 m |

With temperature and wind known, 94 % of scenarios are within 50 m, and 199 of 200 are within 200 m.

![Error against the gap between flyovers](figures/monte_carlo.png)

### When it works well and when it does not

| Factor | Effect | Evidence |
|---|---|---|
| Gap between the two flyovers | No visible effect | Rank correlation −0.11 (p = 0.12); the median error per gap range lies between 7.0 and 14.3 m |
| Temperature | Largest source of error | In the fixed scenario, a 7 °C temperature error (1.2 % in sound speed) with wind ignored takes the error from 12–15 m to 158–164 m; ignoring wind alone gives 21–23 m, so most of it is temperature |
| Wind | Small | In the fixed scenario, ignoring a wind of about 6 m/s takes the error from 12–15 m to 21–23 m |
| Emission-time correction | Required | Treating the propagation delay as a constant gives 171–177 m |
| Angle between the two flight paths | Worse when nearly parallel | For the 35 scenarios with an angle under 15°, the 90th-percentile error is 67.9 m; for other angles it is 29.6 to 33.9 m. The worst case, 577 m, has an angle of 3° |
| Only one flyover | Unusable when the recording time is unknown | In the fixed scenario a single flyover gives errors of 1.4 to 5.5 km |
| Two flyovers overlapping in time | Mostly works | 147 of 150 short-gap scenarios located; median error 9.9 m, 90th percentile 50.9 m |

Full tables are in the [technical notes](docs/technical-notes.md#5-validation-results).

## 6. Assumptions and limitations

**Assumptions built into the model**

- **Steady source frequency.** One fixed source frequency is solved for each flyover. A pilot changing engine speed during the flyover is not modelled and has not been tested.
- **The aircraft's track is known.** Locating needs the ADS-B track of each aircraft. Aircraft without ADS-B, or missing from the data, cannot be used.
- **It is already known which two aircraft they are.** Finding which flights are in the recording, out of all the flights of a day, is not implemented. All results assume that correspondence is known.
- **Uniform atmosphere.** One sound speed and one wind vector for the whole propagation path; no variation with height and no ray bending.
- **Flat ground.** Terrain elevation is not included.

**Range covered by the tests** (synthetic data; nothing outside this range has been checked)

| Quantity | Range |
|---|---|
| Aircraft speed | 45 to 100 m/s |
| Aircraft height above the microphone | 400 to 3000 m |
| Lateral offset | 0 to 3000 m |
| Propeller tone fundamental | 70 to 120 Hz (search band 50 to 180 Hz) |
| Wind speed | 0 to 10 m/s |
| Temperature | 0 to 30 °C |
| Background noise | Stationary white noise |

**Known limitations**

- **Propeller aircraft only.** The method relies on a steady narrow tone. Jets are not handled.
- **Noise has only been tested as white noise.** The detection threshold is calibrated on white noise. Wind noise, voices and traffic in a real environment are more complicated, and the threshold will most likely need re-tuning.
- **Without weather data the accuracy is an order of magnitude worse** (see the previous section).
- **A close, fast pass smears the curve.** The 1.5 s analysis window resolves poorly once the pitch falls by more than a few hertz per second.
- **The confidence region is optimistic.** It reflects noise in the audio only and leaves out errors in the track data. In the fixed scenario the estimate is 13 m from the truth while the 95 % region has an equivalent radius of only about 12 m.
- **Two flyovers are needed, or one flyover plus a known recording time.** The second case has not been tested.

## 7. Uses and boundaries

**What it is suited to**

- Teaching: the Doppler effect, time-frequency analysis, the difference between emission time and reception time, parameter estimation.
- Acoustic measurement: estimating an aircraft's speed and closest distance from its flyover sound with a single microphone.
- Research: quantifying how much location information an ambient recording carries, and what processing removes it.

**Boundaries**

- **Not for locating people.** This project is not for, and should not be used for, determining anyone's location or inferring where someone else's recording or video was made.
- **No code.** This repository holds a description and technical notes only. It contains no source code and none will be provided.
- **Recordings.** This page contains no recordings and no example recordings. Everything shown is synthetic.

One thing should be said plainly: the method is, at its core, inferring where a recording was made from its sound, so it can be misused. That is the reason no code is published. The reference video (section 9) closes with a discussion of countermeasures; one it mentions is making cuts in a video, which breaks the timing relationship between two flyovers.

## 8. Tools

| Tool | Version | Used for |
|---|---|---|
| Python | 3.11.18 | |
| NumPy | 2.4.6 | Numerical computation |
| SciPy | 1.17.1 | Short-time Fourier transform, spline interpolation, least-squares fitting, Nelder–Mead optimisation, median filtering |
| Matplotlib | 3.11.2 | Figures |
| pytest | 9.2.0 | Tests (15 at present, all passing) |

Not used yet, but needed for real data: an audio decoder (such as ffmpeg), a source of historical ADS-B data, terrain elevation data. None of these has been chosen.

## 9. Author, date and reference

- **Author:** [maaaxxxxx1224](https://github.com/maaaxxxxx1224)
- **Page date:** 2026-12-14
- **Reference:** colsto, *I discovered a sound that leaks your exact location (and it's everywhere)*, YouTube, published 2026-11-02, <https://youtu.be/UytYrhYLOKI>. This project is an independent attempt to reproduce the method described in that video. The video's author released no code; the implementation and every figure here were produced independently, and the reference recording used in the video has not been used in this project.
