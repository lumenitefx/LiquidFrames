<p align="center">
  <img src="docs/assets/img/banner.png" alt="Liquid Frames, ReShade frame generation by LumeniteFX" width="100%">
</p>

<h1 align="center">Liquid Frames</h1>

<p align="center">
  <strong>Multi-frame generation for ReShade.</strong><br>
  Up to 6x the frames, at an incredibly low performance cost.
</p>

<p align="center">
  <a href="https://lumenitefx.github.io/LiquidFrames/">Website</a> ·
  <a href="https://www.youtube.com/watch?v=nABRA8Gpyg8">Watch the demo</a> ·
  <a href="https://discord.gg/deXJrW2dx6">Discord</a>
</p>

---

## Status

Liquid Frames is **coming soon**. Join the [Discord](https://discord.gg/deXJrW2dx6) to get on the waiting list.

## Highlights

- **Fixed, fractional and adaptive modes.** Fixed and fractional multipliers, plus an adaptive one that maintains a target FPS.
- **Fixed-refresh, VRR and HDR support.** Includes a mode designed to maximize smoothness on fixed-refresh displays, and learns your display's true VRR max to adapt for smoother frame pacing. G-Sync and FreeSync supported.
- **Any modern GPU.** AMD, Intel and NVIDIA.
- **Wide API support.** Any 64-bit game on DirectX 10/11/12, Vulkan or OpenGL. More API support is coming later.

## Requirements

- Windows 11
- ReShade 6.8.0 with add-on support ([reshade.me](https://reshade.me))
- A 64-bit game

## Installation

1. **Install ReShade.** Use the ReShade build with full add-on support on your game.
2. **Drop in Liquid Frames.** Copy the files from the release archive into the game's binary folder.
3. **Configure.** Open the Liquid Frames tab and pick your preferred frame generation settings.

```
Game/
├─ dxgi.dll
├─ LiquidFrames.addon64
└─ reshade-shaders/
   ├─ Shaders/
   └─ Textures/
```

## Benchmarks

Liquid Frames is compared against Lossless Scaling LSFG 3.1 at 4K, 1440p and 1080p. See the full tables and how they were measured on the [website](https://lumenitefx.github.io/LiquidFrames/#benchmarks).

## FAQ

**Does it work in online games?**
Games with anti-cheat may block ReShade add-ons. Check the game's rules before using it online.

**Which APIs are supported?**
Any 64-bit game on DirectX 10/11/12, Vulkan or OpenGL. More API support is coming later.

**Where do I report bugs?**
Open an issue on GitHub or ask in the LumeniteFX [Discord](https://discord.gg/deXJrW2dx6).

---

<p align="center">© LumeniteFX · Liquid Frames</p>
