# Changelog

See also the [releases](https://github.com/eduardoabreu81/idol-forge-neo/releases).

## v0.2.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The preset is now called **Idol** and shows in Forge's **Preset Editor** (Settings > System), where you can change it
- **Your own Idol presets count** - a preset you save in the Preset Editor for Idol, such as *Idol Fast*, is recognized as Idol: its img2img sampler, schedule, CFG and Shift are used when you pick an Idol checkpoint and when you untick Turbo, and by API requests that leave the Shift out

## v0.1.0 - First Public Preview

- **One picture to a 3D object** inside Forge Neo's img2img tab, on Forge's own loader, samplers and memory management
- **Idol Turbo** - 5 steps instead of 50, with its LoRAs handled for you
- **`.ply`, `.spz` and `.glb`** - choose what to save under **Save as**
- **Turn the finished object** without generating it again
- **A 3D viewer** in the panel, and the background removed for you
