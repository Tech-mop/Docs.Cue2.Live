---
sidebar_label: Building a sequence
title: Tutorial — Building a sequence
cue2_version: v0.2.0:Heaviside
description: Chain cues with Auto-continue and Auto-follow.
---

# Building a sequence

Chain three cues so one GO runs the lot.

## Steps

1. Create three cues: A, B, C (empty shells are fine).  
2. On **A**, set **Continue = Auto-continue**, **Post-wait = 1.0**.  
3. On **B**, set **Continue = Auto-follow**, **Post-wait = 0**.  
4. On **C**, leave **Continue = None**.  
5. Optionally give A and B short pre-waits so you can see the active list timers.  
6. Select **A** and GO.


## Observe

- After A’s pre-wait, B waits 1 s (its Continue timer shows in the active cues area), then B’s content runs.  
- When B’s content ends, C starts immediately.  

## Learn more

- [Cue sequences (reference)](../fundamentals/cue-sequences.md)  
- [Timing model](../fundamentals/timing.md)  
