# MOSAIC · A powered elbow orthosis for stroke rehabilitation

**Senior design · Surface EMG, signal processing and embedded control**

A rehabilitation brace needs to distinguish a deliberate movement from rest. Predicting motion while the user is still was one of the most important errors we studied.

## My signal processing work

I processed six channels of surface EMG sampled at 1 kHz. I checked spectra for electrical interference, applied a causal 20–450 Hz Butterworth filter, and excluded windows containing invalid samples or filter startup transients. I extracted 66 features, including amplitude, waveform length and frequency-band power.

We evaluated elbow, forearm and hand classifiers using recordings from 10 stroke survivors. Comparing the paretic and non-paretic arms of the same participants let us examine differences between limbs. We held out entire participants during evaluation.

## What personalization changed

| Offline elbow classifier | Mean accuracy |
| --- | ---: |
| Single-window linear discriminant analysis | 73.6% |
| Same approach with participant-specific calibration | 83.8% |

Calibration used labeled reference repetitions from the new participant. We evaluated on separate repetitions. In a different experiment, a nine-window classifier predicted movement in 20.4% of stationary windows. That error matters when deciding whether a model should command a motor.

## Hardware

We collected separate recordings using our own electrodes and tested movement commands on an Arduino and servo prototype. The accuracy figures above measure offline classification. They do not establish the performance of an integrated brace in clinical use.

[Back to portfolio](https://github.com/elizabethluo7)
