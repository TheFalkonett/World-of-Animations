# World of Animations (WoA)

*World of Animations* (WoA) is a modding project for *World of Tanks* focused on bringing vehicles more to life through animated components.

Originally started in 2017 as the **UML Utilization Project (UUP)** using [atacms'](https://wgmods.net/search/?owner=48363) [Universal Model Loader (UML)](https://wgmods.net/6776/).
Nowadays the project uses its own animation framework: `WoA_Framework.wotmod`.

Thanks to wotcuk's WoT Havok API, the framework supports spawning of havok models (physics objects).

## Features

* Animated vehicle components
* Delta downloads, so you only download what's new/updated
* Modular `.wotmod` packages
* Animations on NPC tanks
* Havok model spawns

Examples include, but are not limited to:

* Cupolas
* Optics
* Periscopes
* Miniturrets
* Antennas
* Cables
* Bushes
* Shell ejections
* Buckets!!

## Compatibility

World of Animations modifies the 3D models, and on rare occassion the AO/ANM texture.
Therefore the following mods will be incompatible:
* Mods that affect the 3D model of a tank (only if the same tank is affected by WoA)
* Mods that affect the `AO` texture of a tank (e.g. "Clean Camo" by Gravity_Assist)

2D skins however (as long as they don't affect the `AO` or `ANM` texture) will be compatible.

## Installation

WoA can be installed either:

* through the official [installer](https://wgmods.net/561/).
* by cloning this repository into your `mods\$version` folder (this also allows updating via `git pull`).
* manually, by downloading the `.wotmod` files and placing them in the latest `mods\$version` folder.
  * Ensure that `WoA_Framework.wotmod` and `WoA_SharedTextures.wotmod` are also installed.

## Credits

* TheFalkonett — World of Animations Framework & Models
* wotcuk — WoT Havok API & [WoT Blender Toolkit](https://github.com/wotcuk/WoT-Blender-Toolkit)
* SkepticalFox — [Blender Tank Viewer Add-on](https://koreanrandom.com/forum/topic/28240-blender-tank-viewer-add-on/)

## Disclaimer

World of Animations is a community-made modification project and is not affiliated with or endorsed by Wargaming.net.
