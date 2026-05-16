<img src="https://raw.githubusercontent.com/RetroGFX/UnofficialOS/main/distributions/UnofficialOS/logos/unofficialos-logo.png" width=192 align='middle'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[![Latest Version](https://img.shields.io/github/release/RetroGFX/UnofficialOS.svg?color=5998FF&label=latest%20version&style=flat-square)](https://github.com/RetroGFX/UnofficialOS/releases/latest) [![Activity](https://img.shields.io/github/commit-activity/m/RetroGFX/UnofficialOS?color=5998FF&style=flat-square)](https://github.com/RetroGFX/UnofficialOS/commits) [![Pull Requests](https://img.shields.io/github/issues-pr-closed/RetroGFX/UnofficialOS?color=5998FF&style=flat-square)](https://github.com/RetroGFX/UnofficialOS/pulls)
#
UnofficialOS (uOS) is a community developed Linux distribution for handheld gaming devices. It was originally based on and is forked from [Just Enough Linux Operating System (JELOS)](https://github.com/JustEnoughLinuxOS). Our goal is to produce an operating system that has the features and capabilities that we need, and to have fun as we develop it.

## Device Support
UnofficialOS supports a variety of ARM and Intel/AMD based devices<sup>1</sup>.  
| Manufacturer | Device | CPU / Architecture | Kernel | GL driver | Interface |
|--|--|--|--|--|--|
|Anbernic|RG351M|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Anbernic|RG351P|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Anbernic|RG351V|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Anbernic|RG353M|Rockchip RK3566 (ARM)|Rockchip BSP 4.19|Mali|KMS/DRM + EmulationStation|
|Anbernic|RG353P/PS|Rockchip RK3566 (ARM)|Rockchip BSP 4.19|Mali|KMS/DRM + EmulationStation|
|Anbernic|RG353V/VS|Rockchip RK3566 (ARM)|Rockchip BSP 4.19|Mali|KMS/DRM + EmulationStation|
|Anbernic|RG503|Rockchip RK3566 (ARM)|Rockchip BSP 4.19|Mali|KMS/DRM + EmulationStation|
|Anbernic|RG552|Rockchip RK3399 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Anbernic|RG ARC-S/D|Rockchip RK3566 (ARM)|Rockchip BSP 4.19|Mali|KMS/DRM + EmulationStation|
|Anbernic|Win600|AMD Athlon Silver 3050e (x86_64)|Mainline Linux|Radeonsi|Weston + EmulationStation|
|AOKZOE|A1 Pro|AMD 7840u (x86_64)|Mainline Linux|Radeonsi|Weston + Emulation Station|
|Atari|VCS|AMD Ryzen R1606G (x86_64)|Mainline Linux|Radeonsi|Weston + EmulationStation|
|AYANEO|Air / Air Pro|Amd Ryzen 5 5560U / AMD Ryzen 7 5825U (x86_64)|Mainline Linux|Radeonsi|Weston + EmulationStation|
|AYANEO|Air Plus|Amd Ryzen 7 6800U / (x86_64)|Mainline Linux|Radeonsi|Weston + EmulationStation|
|AYANEO|AYANEO 2|Amd Ryzen 7 6800U / (x86_64)|Mainline Linux|Radeonsi|Weston + EmulationStation|
|AYANEO|AYANEO 2S|Amd Ryzen 7 7840U / (x86_64)|Mainline Linux|Radeonsi|Weston + EmulationStation|
|Ayn|Loki Max|Amd Ryzen 7 6800U / (x86_64)|Mainline Linux|Radeonsi|Weston + EmulationStation|
|Ayn|Loki Zero|AMD Athlon Silver 3050e (x86_64)|Mainline Linux|Radeonsi|Weston + EmulationStation|
|BatleXP|G350|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|FriendlyElec|NanoPi R6C/R6S|Rockchip RK3588S (ARMv8-A)|Rockchip 5.10 BSP Linux|Panfrost|Weston + EmulationStation|
|Game Console|R33S|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Game Console|R35S/R36S|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Game Console|K36/Clones|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Gameforce|Ace|Rockchip RK3588S (ARMv8-A)|Rockchip 5.10 BSP Linux|Panfrost|Weston + EmulationStation|
|GPD|Win 4|Amd Ryzen 7 6800U / (x86_64)|Mainline Linux|Radeonsi|Weston + EmulationStation|
|GPD|Win Max 2 (2022)|Amd Ryzen 7 6800U / (x86_64)|Mainline Linux|Radeonsi|Weston + EmulationStation|
|Hardkernel|Odroid Go Advance|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Hardkernel|Odroid Go Super|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Hardkernel|Odroid Go Ultra|Amlogic S922X / Mali G52 M6 (ARMv8-A)|Mainline Linux|Mali|Weston + EmulationStation|
|Hardkernel|Odroid N2/N2+/N2L|Amlogic S922X / Mali G52 M6 (ARMv8-A)|Mainline Linux|Mali|Weston + EmulationStation|
|Indiedroid|Nova|Rockchip RK3588S (ARMv8-A)|Rockchip 5.10 BSP Linux|Panfrost|Weston + EmulationStation|
|MagicX|XU10|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|MagicX|XU Mini M|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Orange Pi|Orange Pi 5|Rockchip RK3588S (ARMv8-A)|Rockchip 5.10 BSP Linux|Panfrost|Weston + EmulationStation|
|Orange Pi|Orange Pi 5+|Rockchip RK3588 (ARMv8-A)|Rockchip 5.10 BSP Linux|Panfrost|Weston + EmulationStation|
|Powkiddy|RGB10|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Powkiddy|RGB10 Max 3|Rockchip RK3566 (ARM)|Rockchip BSP 4.19|Mali|KMS/DRM + EmulationStation|
|Powkiddy|RGB10 Max 3 Pro|Amlogic A311D / Mali G52 M4 (ARMv8-A)|Mainline Linux|Mali|Weston + EmulationStation|
|Powkiddy|RGB20 Pro|Rockchip RK3566 (ARM)|Rockchip BSP 4.19|Mali|KMS/DRM + EmulationStation|
|Powkiddy|RGB20S|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Powkiddy|RGB30|Rockchip RK3566 (ARM)|Rockchip BSP 4.19|Mali|KMS/DRM + EmulationStation|
|Powkiddy|RK2023|Rockchip RK3566 (ARM)|Rockchip BSP 4.19|Mali|KMS/DRM + EmulationStation|
|Powkiddy|V10|Rockchip RK3326 (ARM)|Mainline Linux|Panfrost|Weston + EmulationStation|
|Powkiddy|X55|Rockchip RK3566 (ARM)|Rockchip BSP 4.19|Mali|KMS/DRM + EmulationStation|
|Radxa|Rock 5A|Rockchip RK3588S (ARMv8-A)|Rockchip 5.10 BSP Linux|Panfrost|Weston + EmulationStation|
|Radxa|Rock 5B/5B+|Rockchip RK3588 (ARMv8-A)|Rockchip 5.10 BSP Linux|Panfrost|Weston + EmulationStation|

> <sup>1</sup> While not technically supported, UnofficialOS is known to work well on a variety of generic x86_64 devices including gaming PCs, mini PCs, and laptop computers.

## Community
The UnofficialOS community utilizes Discord for discussion, if you would like to join us please use this link: [Discord](https://discord.gg/BdNey2kZrv)

## Donate
Love this project? Please consider [supporting us on Ko-Fi](https://ko-fi.com/unofficialos)

## Licenses
UnofficialOS is a Linux distribution that is made up of many open-source components.  Components are provided under their respective licenses.  This distribution includes components licensed for non-commercial use only.

### UnofficialOS Branding
UnofficialOS branding and images are licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

#### You are free to
* Share — copy and redistribute the material in any medium or format
* Adapt — remix, transform, and build upon the material

#### Under the following terms
* Attribution — You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.
* NonCommercial — You may not use the material for commercial purposes.
* ShareAlike — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original.

### UnofficialOS Software
Copyright 2021-present UnofficialOS

Original software and scripts developed by the UnofficialOS team are licensed under the terms of the [GNU GPL Version 2](https://choosealicense.com/licenses/gpl-2.0/).  The full license can be found in this project's licenses folder.

### Bundled Works
All other software is provided under each component's respective license.  These licenses can be found in the software sources or in this project's licenses folder.  Modifications to bundled software and scripts by the UnofficialOS team are licensed under the terms of the software being modified.

## Installation
Releases of UnofficialOS may have sepcific considerations or requirements based on the release, please refer to the specific installation instructions provided with each release for the installation process.

## Network Access
* The username for ssh and samba access is "root". The root password is generated during every boot, it can be found in the System Settings menu.

## RetroArch [Hotkeys](https://github.com/RetroGFX/UnofficialOS/wiki/Hotkeys-and-Button-Codes)
* Hotkey Enable: Select (Hold)
  * Exit: Start (Press Twice)
  * Menu: X
  * Favorite: Hold X
  * Show/Hide FPS: Y
  * Save State: R1
  * Load State: L1
  * Rewind: L2
  * Fast-Forward Toggle: R2
> Note: X and Y are reversed on some devices, this is normal behavior.

## Global [Hotkeys](https://github.com/RetroGFX/UnofficialOS/wiki/Hotkeys-and-Button-Codes)
  * Pause: Start
  * Quit: Start+Select
  * Force-Close: L1+Start+Select
  * Skip 5s: R1
  * Back 5s: L1
  * Skip 60s: R2
  * Back 60s: L2
  * Brightness Up: F+Vol-Up or Select+Dpad-Right on some units
  * Brightness Down: F+Vol-Down or Select+Dpad-Left on some units
  * Battery Status: Start+Vol-Up
  * Toggle Wifi: Start+Vol-Down
  * Volume Up: Select+Dpad-Up on some units
  * Volume Down: Select+Dpad-Down on some units
> Note: RG552 and Win600 use R2 rather than F, and some units use Select instead of the F key.
## Credits
Like any Linux distribution, this project is not the work of one person. It is the work of many persons all over the world who have developed the open source bits without which this project could not exist. Special thanks to JELOS, CoreELEC, LibreELEC, Anbernic, and to developers and contributors across the ARM handheld community.
