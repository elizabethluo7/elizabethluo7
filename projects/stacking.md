# Getting a robotic hand unstuck

**CIS 6280 · Elizabeth Luo and Gaurav Goel · Simulation, diffusion policies, JEPA, Google Cloud**

In 44% of baseline runs, the simulated hand placed one box and never placed another. Those runs still had a median of 1,475 of 1,795 steps left. We wanted to know why the hand stopped making progress so early.

## What we tried

The original planner sampled 16 candidate action sequences and used a world model to rank them. Committing to a sequence for longer made actions more consistent but delayed reactions to new camera frames. Across 900 runs that change cost 0.13 boxes per run.

We kept the pretrained models frozen and tested two changes. First, we halved the initial noise used to sample actions. Second, we tracked the wrist target from the command history. If it drifted outside the workspace or stopped crossing between the pickup and stacking areas, a scripted motion lifted the hand and returned it to the starting pose.

## How we checked the result

We isolated each change on 100 matched scenes using the same random draws. Both helped independently, though the benefit of recovery was smaller with low-noise sampling. We then evaluated the combined planner on 300 validation scenes with three random seeds.

| Official benchmark | Mean boxes stacked | Relative compute |
| --- | ---: | ---: |
| Published goal planner | 1.41 | 100% |
| Low-noise sampling with recovery | 1.94 | 22% |

The gain was 0.53 boxes per run, with a 95% interval of 0.43 to 0.63. The final planner used the world model’s image encoder and a single policy sample per step, eliminating candidate rollout search. These results describe simulation performance.

[Back to portfolio](https://github.com/elizabethluo7)
