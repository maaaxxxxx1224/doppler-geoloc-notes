# Technical notes

A companion to the [project description](../README.md): derivations, processing parameters, how the position is solved for, the full validation results, and problems found along the way.

**Every number here comes from synthetic data.** None comes from a real recording.

## 1. Model

### 1.1 Notation

| Symbol | Meaning |
|---|---|
| $`f_0`$ | Source frequency (the propeller's blade-pass frequency) |
| $`f`$ | Frequency heard at the microphone |
| $`c`$ | Speed of sound |
| $`t_e`$, $`t`$ | Emission time and reception time of a sound |
| $`\mathbf{x}(t_e)`$, $`\mathbf{v}(t_e)`$ | Aircraft position and velocity |
| $`\mathbf{p}`$ | Microphone position |
| $`T_0`$ | UTC time of the first audio sample |
| $`g`$ | Doppler factor, $`g = f / f_0`$ |

Coordinates are local east-north-up, in metres, about a reference point.

### 1.2 Still air

With $`r = \lVert \mathbf{p} - \mathbf{x}(t_e) \rVert`$ the aircraft-to-microphone distance at emission and $`\mathbf{n}`$ the unit vector from aircraft to microphone,

```math
t = t_e + \frac{r}{c}, \qquad g = \frac{c}{c - \mathbf{n}\cdot\mathbf{v}}
```

$`\mathbf{n}\cdot\mathbf{v}`$ is the aircraft's velocity component towards the microphone: positive on approach, where the pitch heard is raised.

In practice the question "which emission time corresponds to this reception time" is never solved directly. It is done the other way round: reception time and Doppler factor are computed on a sequence of emission times, then interpolated onto the reception times needed. The aircraft is far slower than sound, so reception time increases monotonically with emission time and the interpolation always works.

### 1.3 With wind

Let $`\mathbf{w}`$ be the wind vector (the direction the air moves). Sound travels at $`c`$ in the frame moving with the air. The travel time $`\tau`$ satisfies

```math
\lVert \mathbf{d} - \mathbf{w}\tau \rVert = c\,\tau, \qquad \mathbf{d} = \mathbf{p} - \mathbf{x}(t_e)
```

a quadratic in $`\tau`$ whose positive root is

```math
\tau = \frac{-\,\mathbf{d}\cdot\mathbf{w} + \sqrt{(\mathbf{d}\cdot\mathbf{w})^2 + (c^2 - w^2)\,\lVert\mathbf{d}\rVert^2}}{c^2 - w^2}
```

The propagation direction is $`\mathbf{n} = (\mathbf{d} - \mathbf{w}\tau)/(c\tau)`$ and the Doppler factor is

```math
g = \frac{c + \mathbf{n}\cdot\mathbf{w}}{c + \mathbf{n}\cdot\mathbf{w} - \mathbf{n}\cdot\mathbf{v}}
```

**How this was checked.** The phase heard equals the source phase at the emission time, so the Doppler factor must equal $`\mathrm{d}t_e/\mathrm{d}t`$. That is pure kinematics and does not depend on the derivation above. Comparing a numerical $`\mathrm{d}t_e/\mathrm{d}t`$ with the formula, on a track that turns, accelerates and descends in an 11 m/s wind, the two differ by less than $`2\times10^{-5}`$. The synthetic audio is also generated from phase and never passes through this formula, so the end-to-end tests check it independently.

### 1.4 The straight, constant-speed case

For speed $`v`$ and closest slant range $`d`$, with time measured from closest approach and emission time written $`\tau`$:

```math
r(\tau) = \sqrt{d^2 + v^2\tau^2}, \qquad v_r(\tau) = \frac{v^2 \tau}{r(\tau)}, \qquad f = \frac{f_0}{1 + v_r/c}
```

For a reception time $`t'`$ (measured from the emission time of closest approach) the emission time has a closed form:

```math
\tau = \frac{c^2 t' - \sqrt{v^2 c^2 t'^2 + (c^2 - v^2)\,d^2}}{c^2 - v^2}
```

This gives the read-off relations in the project description:

- Asymptotic frequencies $`f_\pm = f_0 / (1 \mp v/c)`$, hence $`v = c\,(f_+ - f_-)/(f_+ + f_-)`$ and $`f_0 = 2 f_+ f_- /(f_+ + f_-)`$.
- At closest approach $`\mathrm{d}f/\mathrm{d}t = -f_0 v^2/(c\,d)`$, hence $`d = f_0 v^2/(c\,\lvert\mathrm{d}f/\mathrm{d}t\rvert)`$.
- The closest approach is heard $`d/c`$ after it happens.

This four-parameter model has two jobs: reporting each flyover's speed and slant range, and guiding the curve extraction (section 3). Locating does not use it; that uses sections 1.2 and 1.3 with the real track.

### 1.5 Speed of sound

Dry air: $`c = 331.3\sqrt{1 + T/273.15}`$ m/s with $`T`$ in °C. About 340.3 m/s at 15 °C and 344.4 m/s at 22 °C, a difference of 1.2 %.

## 2. Processing parameters

| Step | Parameters |
|---|---|
| Resampling | 1200 Hz |
| Short-time Fourier transform | Hann window 1.5 s, hop 0.25 s, 4x zero-padding (frequency grid spacing about 0.17 Hz) |
| Background normalisation | Each frequency divided by a background level derived from its lower quartile over the whole recording; each frame then divided by its median across the band |
| Harmonic stacking | Mean of the normalised power at the fundamental and the 2nd and 3rd harmonics |
| Fundamental search band | 60 to 180 Hz (50 to 180 Hz in the random-scenario validation) |
| Event detection | Strongest value in the band per frame, 8 s median smoothing; an event is where this exceeds the noise level by 6 deviations; anything shorter than 20 s is dropped |
| Points on a curve | Strength must exceed the 99th percentile of the strongest single-frame value in pure noise |
| Minimum size of a curve | 60 frames (15 s), filling at least half of its own time span |

**Lower quartile rather than median for the background.** In a short recording a tone can sit on one frequency for more than half the time (the ends of the curve are flat), and a median would divide it out as background.

**Detection threshold calibrated on pure noise.** White noise is run through the same chain, and the typical level and spread of the strongest per-frame value are measured and used as the threshold. The earlier approach estimated the noise level from the quieter parts of the recording itself; when aircraft are audible throughout, that estimate comes out too high and the fainter aircraft is missed.

## 3. Extracting the frequency curves

A recording may contain several aircraft, audible at the same time, with frequency curves that cross. They are peeled off one at a time:

1. Find the strongest event in the stacked band and trace a rough path through it by dynamic programming.
2. Take the loudest moment on the path (an aircraft is loudest when closest, which is also where the pitch drops) and fit the straight-line model of section 1.4 to the 25 s either side of it.
3. Along the fitted curve, in each frame, take the strongest point within 2.5 Hz of the curve. The window widens in three stages (45 s either side, 90 s, everything), with a refit at each stage.
4. Remove this aircraft's fundamental and harmonics from the **un-stacked** spectrogram, re-stack, and go back to step 1 for the next one.
5. Once all are found, trace each one again: remove every other aircraft's tone first, then pick points on the cleaned spectrogram.

**Why grow along a model.** When two aircraft's frequency ranges overlap, the rough path runs from the tail of the first straight onto the falling curve of the second, giving a false curve that "drops twice". Growing along a single-flyover model leaves the other aircraft's curve far from the model, so it is not picked up.

**Why remove tones from the un-stacked spectrogram.** Harmonic stacking creates ghost copies of a tone at fractions of its frequency (one half, two thirds, and so on). Masking those ghosts after stacking means blanking so many lines that another aircraft's curve gets cut to pieces. Removing only the real fundamental and harmonics before stacking makes the ghosts disappear on their own.

**Why a second pass.** The curve extracted first can have its tail pulled towards a ghost of another aircraft. In one test scenario the tail was pulled off by 2.6 Hz; after the second pass it was within 0.3 Hz of the truth.

## 4. Solving for the position

### 4.1 Cost function

The curve extracted for flyover $`k`$ is a set of points $`(t_i, f_i)`$ with weights $`w_i`$ (by signal-to-noise ratio, capped). For a candidate position $`\mathbf{p}`$ and start time $`T_0`$ the model gives a Doppler factor $`g_k(t_i + T_0;\,\mathbf{p})`$. The best source frequency has a closed form:

```math
\hat f_{0,k} = \frac{\sum_i w_i\, f_i\, g_{k,i}}{\sum_i w_i\, g_{k,i}^2}
```

The cost is the weighted RMS residual over all flyovers, in hertz:

```math
J(\mathbf{p}, T_0) = \sqrt{\frac{\sum_k \sum_i w_i \left(f_i - \hat f_{0,k}\, g_{k,i}\right)^2}{\sum_k \sum_i w_i}}
```

All flyovers share the same $`T_0`$.

### 4.2 Search

1. Lay a 250 m grid over the search area.
2. For each grid point, try start times within 10 s either side of the $`T_0`$ that lines up the first flyover's closest approach, in 0.25 s steps, and keep the lowest cost.
3. Take the few lowest-cost grid points that are well separated, refine each with the Nelder–Mead method over east position, north position and $`T_0`$, and keep the best.

The model track does not have to cover every point of a curve; covering at least 70 % of its weight is enough.

### 4.3 Handling the track

ADS-B provides both position and velocity samples. The two are interpolated separately: positions give the geometry, and the reported velocity is used directly for the Doppler factor. The reason is the first item of section 6.

### 4.4 Confidence region

The cost is recomputed on a fine grid around the optimum and converted to $`\Delta\chi^2`$; the region below 5.99 is taken as the 95 % confidence region. Neighbouring points on a curve come from overlapping analysis windows and are not independent, so the point count is scaled down by the ratio of hop to window length.

This region reflects noise in the audio only. It **does not include errors in the track data** and is therefore too small. In the fixed scenario the estimate is 13 m from the truth and the region's equivalent radius is about 12 m, with the truth on its edge.

## 5. Validation results

### 5.1 How the synthetic data is made

- **Audio:** synthesised from phase. Each received sample corresponds to an emission time, and the source phase at that time is used. A fundamental plus 2nd and 3rd harmonics, each half the amplitude of the one before, falling off as 1/r with distance, with white noise added.
- **Tracks used for locating:** the true tracks degraded to look like ADS-B. One point per second, 5 m of noise on horizontal position, altitude rounded to 25 ft, 0.5 m/s of noise on velocity.
- **Recorder clock:** the sample rate has a random error with a standard deviation of 30 parts per million.
- **Random in the random scenarios:** the gap between the two flyovers, microphone position and elevation, headings, speeds, heights, lateral offsets, turn rates, accelerations, climb rates, tone frequencies, loudness, wind speed and direction, temperature.

The synthetic audio and the locating model share the same uniform-atmosphere assumption. A real atmosphere has temperature and wind that change with height; that error does not exist in the synthetic data.

### 5.2 Random scenarios, gap 60 to 1800 s

All 200 scenarios were located. Search area 20 × 20 km.

With temperature and wind known, the overall median error is 9.1 m, the 90th percentile 38.9 m and the worst 577 m. The error in recording start time has a median of 0.09 s and a 90th percentile of 0.49 s.

By gap between the two flyovers:

| Gap (s) | Scenarios | Median error (m) | 90th percentile (m) | Within 50 m | Median error without weather data (m) |
|---|---|---|---|---|---|
| 60–260 | 23 | 8.0 | 25.8 | 100 % | 113.2 |
| 260–600 | 29 | 14.3 | 60.7 | 83 % | 90.2 |
| 600–1000 | 45 | 10.5 | 39.0 | 93 % | 90.9 |
| 1000–1400 | 55 | 9.1 | 24.7 | 96 % | 110.4 |
| 1400–1800 | 48 | 7.0 | 30.9 | 96 % | 75.7 |

The rank correlation between error and gap is −0.11 (p = 0.12): no visible dependence.

By angle between the two flight paths:

| Angle (°) | Scenarios | Median error (m) | 90th percentile (m) | Within 50 m |
|---|---|---|---|---|
| 0–15 | 35 | 11.4 | 67.9 | 80 % |
| 15–30 | 27 | 9.7 | 29.6 | 96 % |
| 30–60 | 79 | 8.6 | 33.9 | 96 % |
| 60–90 | 59 | 8.8 | 31.2 | 98 % |

By closest slant range of the farther flyover:

| Slant range (m) | Scenarios | Median error (m) | 90th percentile (m) | Within 50 m |
|---|---|---|---|---|
| 0–1500 | 5 | 8.9 | 21.4 | 100 % |
| 1500–2500 | 48 | 7.3 | 29.3 | 98 % |
| 2500–3500 | 119 | 10.3 | 32.6 | 94 % |
| 3500–6000 | 28 | 9.2 | 56.6 | 86 % |

The scenarios with the largest errors:

| Gap (s) | Angle (°) | Slant ranges (m) | Error (m) |
|---|---|---|---|
| 1007 | 3 | 718 / 2895 | 576.9 |
| 572 | 9 | 3779 / 1567 | 136.1 |
| 1737 | 15 | 3270 / 2964 | 105.7 |
| 1082 | 16 | 2923 / 3249 | 81.8 |
| 575 | 6 | 879 / 3557 | 68.0 |
| 542 | 4 | 3255 / 2840 | 67.6 |

All six have an angle of 16° or less.

### 5.3 Random scenarios, short gaps of 60 to 260 s

In this range the two flyovers overlap in time. 147 of 150 scenarios were located; in 1 fewer than two curves were extracted, and in 2 more than two. The causes of these 3 failures have not been investigated individually.

For the 147 that were located: median error 9.9 m, 90th percentile 50.9 m, worst 1355 m (an angle of 3°).

When the two curves are close together, which curve belongs to which aircraft cannot be told from their order in time. Both pairings are computed and the one with the smaller residual is kept. No wrong pairing occurred in the 150 scenarios.

### 5.4 Model comparison on the fixed scenario

One scenario, three noise realisations, changing only the model:

| Model | Position error (m) | Start-time error (s) | Residual (Hz) |
|---|---|---|---|
| Full model (true temperature and wind) | 11.9 – 14.6 | 0.03 – 0.04 | 0.147 – 0.155 |
| True temperature, wind ignored | 20.5 – 22.6 | −0.04 – −0.03 | 0.147 – 0.155 |
| No weather data (15 °C and calm assumed) | 158.2 – 163.8 | −0.51 – −0.45 | 0.228 – 0.238 |
| No emission-time correction (constant propagation delay) | 170.7 – 176.9 | 1.16 – 1.18 | 0.455 – 0.462 |
| One flyover only, start time unknown | 1422 – 5473 | | |

Scenario: temperature 22 °C, wind about 5.8 m/s. The two aircraft fly at 62 and 95 m/s with closest slant ranges of 1848 and 2481 m.

What the straight-line model reads off each curve, against the truth (one noise realisation):

| | Speed (m/s) | Closest slant range (m) | Source frequency (Hz) |
|---|---|---|---|
| First flyover | 62.9 (true 62.0) | 1811 (true 1848) | 79.85 (true 80.0) |
| Second flyover | 95.0 (true 95.0) | 2485 (true 2481) | 125.95 (true 125.0) |

The slant range of the first flyover is off by 2 % and the source frequency of the second by 0.8 %. Neither aircraft satisfies the straight, constant-speed assumption (the first is in a slow turn, the second is decelerating), which is the likely cause, though this has not been checked separately.

## 6. Problems found along the way

In order of impact. Each was first noticed as an anomaly in the results and then traced to its cause.

**Velocity obtained by differentiating position is unusable.** The first version put a spline through the noisy position samples and differentiated it. With one sample per second and 5 m of position noise, differentiation turns that into several m/s of velocity noise; the modelled curve jittered by several hertz and the fixed scenario located to 354 m. Interpolating the reported velocity directly gave 13.9 m.

**A single scenario hid a crash.** Validation started on one fixed scenario. Switching to random scenarios immediately produced cases where every candidate position was ruled out: a loud aircraft is audible for the whole length of its track, so the extracted curve is slightly longer than the modelled one, and at the time the model had to cover every point of the curve. The fixed scenario happened not to trigger it.

**The noise level cannot be estimated from the recording itself.** See section 2.

**Two curves get joined into one.** See section 3. Before this item and the previous one were fixed, only 112 of the 150 short-gap scenarios could be located; afterwards, 147.

**The rough path's smoothness penalty favoured the half-frequency ghost.** The penalty was on slope. The half-frequency ghost has half the slope and, estimated from the harmonic amplitudes of the synthetic audio, is only about 1 dB weaker than the fundamental, so the ghost was sometimes extracted instead. A ghost does not harm locating by itself (the source frequency is a free quantity and the curve has the same shape), but it throws off the peeling that follows. The rough path is now barely smoothed and only provides a starting point for the model-guided trace.

**Too much was blanked when masking harmonic ghosts.** See section 3.

## 7. Not done

- Testing on real recordings.
- Reading real ADS-B data and filtering out jets by aircraft type.
- Finding which two flights are in a recording out of all flights (filtering by time offset, speed and slant range, plus the constraint that no other aircraft was heard between the two flyovers).
- Terrain elevation.
- Temperature: treating the sound speed as a parameter to estimate, or bringing in weather records. The model comparison shows this is the largest source of error.
- One flyover with a known recording time.
- Track errors in the confidence region.
- A source frequency that changes during the flyover.
