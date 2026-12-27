# Controlling a scrolling interface with muscle activity and sound

**Human–cockroach–machine interface · MATLAB · Python · NI myDAQ · BIOPAC**

Our team built a device that used a cockroach leg and a motorized sliding platform to mimic two touchscreen gestures. A sustained forearm contraction triggered a scrolling motion. An audio cue triggered a double tap.

![EMG-triggered platform motion and synchronized browser scrolling](hcmi.gif)

## Where the physical interface broke down

We could make the leg move consistently, but it exerted too little force to activate the touchscreen reliably. Conductive film, added weight and multiple legs didn’t solve the problem.

We kept the rack-and-pinion mechanism and synchronized it with a browser demonstration. MATLAB measured how long the RMS muscle signal stayed above a threshold and checked the audio spectrum for a cue. It sent commands over UDP to a Python process that performed the corresponding browser actions. This let us demonstrate the gestures even when the screen missed physical contact.

## Comparing the inputs

We tested each input with 10 intended triggers and 10 negative trials.

| Input | Expected motion on cue | False triggers |
| --- | ---: | ---: |
| Forearm EMG | 10/10 | 0/10 |
| Microphone | 8/10 | 5/10 |

The microphone triggered a double tap in half the negative trials. Improving audio detection would be my first priority before using it for hands-free control.

[Related project · EMG game controller](emg.md) · [Back to portfolio](https://github.com/elizabethluo7)
