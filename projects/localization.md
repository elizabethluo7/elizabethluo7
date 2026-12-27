# Estimating campus location from a photograph

**CIS 5190 · Img2GPS · Team project · Hugging Face, ResNet-18, Vision Transformer**

Our best model placed a campus photograph **24.8 meters from its true location on average** on the test set. The baseline averaged 75.48 meters.

We replaced the classification head of a pretrained vision model with two outputs for latitude and longitude. I compared ResNet-18 with a vision transformer under light and heavy image augmentation. The transformer performed better in both settings.

We fine-tuned the entire transformer with color jitter and Adam at a learning rate of 0.0001. We trained on normalized coordinates using mean squared error, then converted predictions back to geographic coordinates to measure distance in meters.

We used a 70/15/15 split. A next experiment would keep nearby viewpoints in the same split to test how well the model localizes an unfamiliar stretch of campus.

[Back to portfolio](https://github.com/elizabethluo7)
