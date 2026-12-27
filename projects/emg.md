# A wrist exercise game controlled by muscle activity

**Surface EMG · Analog circuits · Arduino · Raspberry Pi**

Our team built a game for practicing wrist extension. A brief contraction made the bird jump, a sustained contraction kept it climbing, and a motorized counter tracked progress through six obstacles. I helped assemble the hardware and worked on the enclosure.

![The bird clears a pipe beside a live forearm EMG trace as the mechanical counter advances](emg.gif)

## Turning a contraction into a jump

We amplified, filtered and rectified the signal from forearm electrodes. An Arduino sent the measurements over Bluetooth to a Raspberry Pi, which displayed the live signal alongside the game.

We set a threshold for each player at the start of a session. A single contraction could otherwise register as several jumps, so we added a short interval after a trigger before accepting another jump. We tested sustained movement separately to check that players could still keep the bird climbing.

## Testing the controls

Three team members completed 900 test windows in total.

| Intended input | Observed response | Rate |
| --- | --- | ---: |
| Brief contraction | 292 jumps in 300 attempts | 97.3% |
| Sustained contraction | 299 continued climbs in 300 attempts | 99.7% |
| Rest | 4 unintended jumps in 300 windows | 1.3% |

These tests measured controller reliability. We did not evaluate clinical rehabilitation outcomes.

[Related project · MOSAIC rehabilitation brace](mosaic.md) · [Back to portfolio](https://github.com/elizabethluo7)
