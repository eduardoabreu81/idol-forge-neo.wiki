# Overview

Every option tested so far, rated from 1 to 5 for **quality** and for **speed**, as a quick map. The ratings come from looking at the results and from the measured times. They are from individual tests with a handful of objects, not benchmarks.

| Rating | |
| --- | --- |
| 🟦🟦🟦🟦🟦 | 5 - the best tested |
| 🟩🟩🟩🟩 | 4 - good |
| 🟨🟨🟨 | 3 - acceptable |
| 🟧🟧 | 2 - weak |
| 🟥 | 1 - do not use |

## Sampling

| Option | Quality | Speed | Notes |
| --- | --- | --- | --- |
| **50 steps, CFG 4** (the Idol preset) | 🟦🟦🟦🟦🟦 | 🟧🟧 | The reference: the sharpest result, the most faithful colours |
| **Idol Turbo, 5 steps** | 🟩🟩🟩🟩 | 🟦🟦🟦🟦🟦 | A good shape, softer, with paler colours |

## File types

| Option | Quality | Size | Notes |
| --- | --- | --- | --- |
| **`.ply`** | 🟦🟦🟦🟦🟦 | 🟧🟧 17 MB | The full object |
| **`.spz`** | 🟦🟦🟦🟦🟦 | 🟦🟦🟦🟦🟦 3.4 MB | Practically the same object: a visible colour difference of at most 0.4% in our measurement |
| **`.glb`**, from a figure or a render | 🟨🟨🟨 | 🟩🟩🟩🟩 11 MB | A draft: the shape and colours hold, fine detail goes |
| **`.glb`**, from an anime drawing | 🟧🟧 | 🟨🟨🟨 19 MB | The face does not survive: use the `.ply` or `.spz` |

## Input pictures

| Option | Result | Notes |
| --- | --- | --- |
| **A rendered 3D figure** | 🟦🟦🟦🟦🟦 | The best case: the shading in the picture tells the model the shape |
| **A rendered character** | 🟦🟦🟦🟦🟦 | Parts the picture hides are guessed, as the axolotl's long tail |
| **A flat anime drawing** | 🟨🟨🟨 | Good from the front; lines and painted shadows become colour, and the back is less convincing |
| **Very simple drawings** | 🟧🟧 | A plain circle came out as something like a mushroom: there is too little to go on |
| **A photograph** | Not rated | The **Photo** input type runs, but no real photograph has been tested yet |
| **A busy background** | Not rated | Not tested yet |

## Details

- [Examples](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Examples): the results these ratings come from
- [Settings and Controls](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Settings-and-Controls): what each setting does
