# World of Animations (WoA)

*World of Animations* (WoA) is a modding project for *World of Tanks* focused on bringing vehicles more to life through animated components.

Originally started in 2017 as the **UML Utilization Project (UUP)** using [atacms'](https://wgmods.net/search/?owner=48363) [Universal Model Loader (UML)](https://wgmods.net/6776/).
The project nowadays uses its own animation framework `WoA_Framework.wotmod`.

## Features

* Animated vehicle components
* Delta downloads, so you only download what's new/updated
* Modular `.wotmod` packages
* Lightweight integration

Examples include, but are not limited to:

* Cupolas
* Optics
* Periscopes
* Miniturrets
* Antennas
* Cables
* Bushes
* Buckets!!

## Compatibility

World of Animations modifies the 3D models, and on rare occassion the AO texture.
Therefore the following mods will be incompatible:
* Mods that affect the 3D model of a tank (only if the same tank is affected by WoA)
* Mods that affect the `AO` texture of a tank (e.g. "Clean Camo" by Gravity_Assist)

2D skins however (as long as they don't affect the `AO` texture) will be compatible.

## Installation

WoA can be installed either:

* through the official [installer](https://wgmods.net/561/).
* by cloning this repository into your `mods\$version` folder (this also allows updating via `git pull`).
* manually, by downloading the `.wotmod` files and placing them in the latest `mods\$version` folder.
  * Ensure that `WoA_Framework.wotmod` and `WoA_SharedTextures.wotmod` are also installed.

## Disclaimer

World of Animations is a community-made modification project and is not affiliated with or endorsed by Wargaming.net.
