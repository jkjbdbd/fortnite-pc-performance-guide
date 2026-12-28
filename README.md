# Fortnite PC Performance Guide

A stability-first starting point for improving frame consistency and input responsiveness using Fortnite's in-game settings and normal driver controls. These are starting points, not guaranteed optimal settings: results vary by hardware, game updates, and display.

> This is a community guide and is not affiliated with or endorsed by Epic Games. It does not modify game files, automate gameplay, or bypass anti-cheat.

## Start with a safe baseline

1. Install Fortnite and graphics drivers through their official sources. Restart after driver updates.
2. In the Epic Games Launcher, use **Library → Fortnite → … → Manage → Verify** if the game is crashing or behaving unexpectedly.
3. In Fortnite, start from the current default settings and change one setting at a time. Record the original value so you can revert.
4. Test in a real match, not only in the lobby. Shader compilation, map activity, and background tasks can affect results.

## In-game settings to try

Names and availability can change between Fortnite updates.

| Setting | Stability-first starting point | Adjust when |
| --- | --- | --- |
| Window Mode | Fullscreen, if available; otherwise use the mode that behaves best on your system | Choose windowed/borderless if you rely on frequent app switching or fullscreen causes issues |
| Resolution | Your display's native resolution | Lower it only if the GPU is consistently the bottleneck |
| 3D Resolution | 100% | Reduce gradually if you need more GPU headroom; image quality will decrease |
| Frame Rate Limit | A cap your PC can sustain in busy matches; prefer consistent frame times over a very high peak | Lower the cap if frame pacing is uneven, temperatures rise, or performance drops during fights |
| V-Sync | Off for lower input latency | Turn it on if screen tearing bothers you; it can add latency |
| Rendering Mode | Try Performance mode for a lighter workload; try DirectX 11 if another mode is unstable | DirectX 12 may perform better on some newer systems, but can stutter while shaders are first built after an update |
| Shadows | Off or Low | Raise only if you prefer the visual effect and have performance headroom |
| Effects / Post Processing | Low | Increase selectively if performance remains consistent |
| Textures | Low or Medium on limited video memory; higher only when memory headroom is available | Reduce if you see texture streaming problems or memory-related stutters |
| View Distance | Medium as a balanced starting point | Increase if visibility matters more and performance permits |
| NVIDIA Reflex (if shown) | On; use On + Boost only if temperatures and power are not a concern | The option is hardware-dependent and may not appear on every system |

For competitive play, a sensible frame cap is usually better than an uncapped rate that repeatedly spikes and falls. Use the highest cap that remains smooth in demanding gameplay on your own system; there is no universal FPS number.

## System-side stability checklist

- Download GPU drivers from NVIDIA, AMD, or Intel, as applicable. If a new driver causes problems, use the vendor's supported rollback process.
- Keep Windows and Fortnite up to date, and leave the system at stock CPU/GPU settings while troubleshooting. Revert unstable overclocks or undervolts.
- On a laptop, play while plugged in and make sure vents are unobstructed. Avoid third-party "FPS booster" utilities and registry tweaks.
- Close resource-heavy apps if needed. If troubleshooting an overlay, disable only that overlay temporarily and restore it if it makes no difference.
- Do not disable antivirus, Windows security features, or anti-cheat. Do not edit Fortnite configuration or game files with unofficial tweak packs.

## If performance gets worse

1. Revert the last setting you changed.
2. Restart Fortnite and test again in a match.
3. Verify the game files in the Epic Games Launcher.
4. Check CPU/GPU temperatures, available memory, and whether the system is thermal- or power-limited using trusted vendor tools.
5. If crashes persist, return to defaults and consult Epic Games Player Support or your hardware vendor.

## Sharing and updates

This guide intentionally avoids downloadable config files and scripts so readers can apply settings in-game and undo them safely. When updating recommendations, note the Fortnite version/date and test on more than one hardware configuration; do not describe a setting as universally stable based on a single PC.
