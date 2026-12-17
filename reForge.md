# Idol on reForge

The extension runs on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6) with the same install as on Forge Neo. There it has a tab of its own, **Idol**, and changes no reForge file. Removing the extension leaves reForge as it was.

[![The Idol tab of reForge: the picture on the left, the object on the right](https://raw.githubusercontent.com/wiki/eduardoabreu81/idol-forge-neo/media/reforge-tab.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/idol-forge-neo/media/reforge-tab.jpg)

## Setup

| Part | File | Folder |
| :--- | :--- | :--- |
| Idol denoiser | `idol_fp16` | `models/diffusion_models` or `models/Stable-diffusion` |
| Image encoder | `dino_v3_vit_h_bf16` | `models/clip_vision` or `models/text_encoders` |
| FLUX.2 VAE | `flux2-vae` | `models/VAE` |
| Idol decoder | `idol_decoder_fp16` | `models/VAE` |

The links to the files are on the [Models](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Models) page. The background remover and the two Turbo LoRAs download by themselves the first time they are needed, into `models/Idol`.

## Use

1. Open the **Idol** tab. The line under the buttons says **Ready** and names the files it found, or tells you which one is missing and where it goes. Press **Refresh** after adding files
2. Drop one picture into **Input image**: one object on a plain background, or a PNG with transparency
3. Press **Generate** in this tab. The checkpoint, VAE and text encoder at the top of the page do not matter here
4. Turn the object with the mouse in **Idol object**. Below it, **The picture the model saw** shows the cut-out that was used

**Idol Gaussians**, **Idol Turbo**, **Save as** and the rotation work as described in [Settings and Controls](https://github.com/eduardoabreu81/idol-forge-neo/wiki/Settings-and-Controls). The steps, CFG, shift and seed are in the tab too; the defaults are 50 steps, CFG 4 and shift 3, and **Idol Turbo** sets 5 steps and CFG 1.

The objects are saved in `outputs/3d`, with the JSON file of their settings.

## Compared with Forge Neo

[![A sneaker and a tin robot made on reForge: the input picture and four sides of each object](https://raw.githubusercontent.com/wiki/eduardoabreu81/idol-forge-neo/media/reforge-objects.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/idol-forge-neo/media/reforge-objects.jpg)

*Made on reForge, 50 steps, 262,144 Gaussians, seed 42. The picture on the left is the input.*

- With the same picture, settings and seed, the object is nearly the same. Small parts the picture does not show can differ
- **Idol Turbo** is softer on both
- With a transparent PNG, the cut-out is used as it is on both: a hole in it becomes a hole in the object
- An object takes 45 to 75 seconds on an A40 at 50 steps, and about 10 seconds with Idol Turbo. With the card limited to 8 GB it used up to 4.8 GB, and took 84 seconds

## API

`POST /idol/v1/generate` makes an object from a picture in base64. Only `image` is required:

```json
{"image": "<base64>", "num_gaussians": 262144, "turbo": false, "formats": [".ply", ".spz"], "seed": -1}
```

The answer has the `seed`, a `message`, and `base`: the path of the saved files, without the extension.
