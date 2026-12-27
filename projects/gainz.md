# gAInz · Exercise feedback from a webcam

**CIS 5810 · Team project · Flask, MediaPipe BlazePose, FastDTW, OpenAI API**

A shoulder press can look uneven when the camera is off to one side. We wanted to distinguish changes in form from changes in viewpoint, so we recorded presses at 0°, 45° and 90° and varied the distance to the camera.

## What I built

I evaluated MoveNet and BlazePose, worked on aligning the user’s pose with the instructor’s, and built the interface for recording or uploading a video. I also integrated retrieval-augmented feedback with the movement analysis. After each recording, users could watch their tracked movement alongside the instructor’s demo and read coaching suggestions.

## Comparing two repetitions

1. **Viewpoint.** BlazePose estimates 33 landmarks per frame. We matched torso lengths and used Kabsch alignment on relatively stable joints to account for camera position and orientation.
2. **Timing.** We used FastDTW to align joint-angle sequences so that a slower press could still be compared with a faster demonstration.
3. **Form.** For presses we examined elbow and shoulder angles and forearm asymmetry. For squats we compared the angle at each knee using the hip, knee and ankle landmarks.

We tested shoulder presses, squats and jumping jacks. Feedback came after recording, and poor landmark tracking could still lead to misleading advice.

[Team repository and demo deck](https://github.com/jimena-olr/gAInz_cis5810) · [Back to portfolio](https://github.com/elizabethluo7)
