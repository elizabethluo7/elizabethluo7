# Estimating campus location from a photograph

**Computer vision · Neural networks · Image augmentation**

I trained a neural network to estimate GPS coordinates from campus images. Predicting coordinates let me evaluate a mistake in meters, so an estimate just around the corner and one across campus received different penalties.

I compared network architectures and image augmentation techniques to see how they affected localization. The model achieved a **mean localization error of 24.8 meters** on the campus task.

A follow-up I’d like to explore is how the error changes when nearby viewpoints are kept together in the same dataset split. That would help distinguish recognizing a familiar view from localizing a new one.

[Back to portfolio](https://github.com/elizabethluo7)
