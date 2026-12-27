# gAInz · Exercise feedback from a webcam

**CIS 5810 · Team project · Flask, MediaPipe, OpenAI API**

Two people can perform the same squat at different speeds. Comparing the same frame number in both videos can put one person at the bottom of the movement and the other halfway back up.

Our web app used pose landmarks and dynamic time warping to align movement sequences with instructor examples. We worked with squats, overhead presses and jumping jacks. I worked on comparing user movements with reference form and testing how changes in form and camera angle affected tracking.

We used retrieval-augmented generation to turn pose-derived measurements into personalized feedback. A useful test was to repeat an exercise from another angle and examine whether the apparent difference came from the movement or the camera viewpoint.

[Team repository and demo deck](https://github.com/jimena-olr/gAInz_cis5810)

[Back to portfolio](https://github.com/elizabethluo7)
