# Decoding finger movements from cortical recordings

**Brain-computer interfaces · Python, SciPy and scikit-learn**

I used electrocorticography (ECoG) recordings to predict continuous finger movement. A data glove provided a movement trace to compare against each prediction.

## From voltage to movement

1. Split the 1 kHz recordings into 100 ms windows with a 50 ms step.
2. Estimate power spectra using Welch’s method and summarize power across frequency bands.
3. Combine successive feature windows so the decoder can use recent neural activity.
4. Fit subject-specific regression models, including ridge regression and random forests.
5. Smooth predicted trajectories and interpolate them to the original sampling rate.

## Validation

Adjacent windows share samples. Randomly mixing them between training and validation could make the task look easier. I used chronological splits and time-series cross-validation, then calculated Pearson correlation between predicted and measured movement. Correlation describes how closely the trajectories vary together. It can still be high when predicted movement amplitudes are off.

[Back to portfolio](https://github.com/elizabethluo7)
