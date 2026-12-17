# Idol for Forge Neo

Turn **one picture of an object into a 3D Gaussian splat** with [Idol](https://huggingface.co/speridlabs/idol) inside [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo) or [reForge](https://github.com/eduardoabreu81/idol-forge-neo/wiki/reForge). On Forge Neo you use the same checkpoint selector and **Generate** button as for any other model, in the img2img tab; on reForge it has a tab of its own. Either way you give it one picture and get the whole object, including the sides the picture never showed.

[![A cowboy figure next to the 3D object made from it, turning](https://raw.githubusercontent.com/wiki/eduardoabreu81/idol-forge-neo/media/cowboy-50-steps.gif)](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Examples)

> [!IMPORTANT]
> **Work in progress.** Tested in Forge Neo 2.31 and in reForge, with a handful of objects.

## What it does

- **One picture to a 3D object**, up to 1,048,576 Gaussians, from a render, a generated image or a photo, with the background removed for you.
- **Idol Turbo:** 5 steps instead of 50, with its LoRAs handled for you ([Getting Started](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Getting-Started#idol-turbo)).
- **Three file types:** `.ply`, `.spz` and a `.glb` mesh ([Settings and Controls](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Settings-and-Controls#save-as)).
- **Turn the finished object** without generating it again.
- **Native Forge:** Forge Neo's own loader, samplers and memory management. No separate program, no new tab, no extra Python packages, no Forge file changed. On reForge it runs on ComfyUI's code, in its own tab.

## Where to start

| | |
| --- | --- |
| New here | [Getting Started](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Getting-Started) |
| Which files and settings | The [Overview](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Overview) rates every tested option from 1 to 5 |
| See what it can do | [Examples](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Examples) |
| You use reForge | [Idol on reForge](https://github.com/eduardoabreu81/idol-forge-neo/wiki/reForge) |
| Something went wrong | [Troubleshooting](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Troubleshooting) |
| What changed in each version | [Changelog](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Changelog) |

## What to expect

On a modest graphics card, an object takes about 3 minutes at 50 steps and under a minute with Idol Turbo, including the background removal. The splat is the real result: faithful from the picture's side, and a good guess from the others. The mesh is a draft.

[Repository and README](https://github.com/eduardoabreu81/idol-forge-neo) · [Report a problem or suggest a feature](https://github.com/eduardoabreu81/idol-forge-neo/issues)
