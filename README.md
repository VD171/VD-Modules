<!--
  ======================================================================
   VD Modules  ::  the home and catalog of VD171's Android ecosystem
   Root modules, apps, firmware and tools, with the flashable ones distributed through MMRL.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: GPL-3.0-or-later

   Licensed under the GNU GPL-3.0-or-later. See the LICENSE file.

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
   Source         : https://github.com/VD171/VD-Modules
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->

# VD Modules

<p align="center">
  <img src="assets/cover.webp" alt="VD Modules" width="640">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-1a7f37" alt="License"></a>
  <a href="https://github.com/VD171/VD-Modules/stargazers"><img src="https://img.shields.io/github/stars/VD171/VD-Modules?color=d29922" alt="Stars"></a>
  <img src="https://img.shields.io/badge/MMRL-compatible-0969da" alt="MMRL compatible">
</p>

<p align="center">
  <b>The home of VD171's Android ecosystem.</b><br>
  Root modules, apps, device firmware and tools in one place, with the flashable ones delivered to your root manager through MMRL and kept up to date on their own.
</p>

<p align="center">
  <a href="#install-via-mmrl">Install via MMRL</a> ·
  <a href="#the-catalog">Catalog</a> ·
  <a href="#how-updates-reach-you">Updates</a> ·
  <a href="https://t.me/Priv8_VD">Channel</a>
</p>

---

## What this is

VD Modules is two things at once.

It is the **catalog** of everything VD171 builds in the open: root modules for KernelSU, APatch and Magisk, Android apps, device firmware and kernels, and a few datasets and tools. And it is the **MMRL repository** that distributes the flashable modules, so your root manager installs them and keeps them current without manual flashing.

Add it once (below) for the flashable modules. Browse the catalog for everything else. Every project lives in its own repository, with its own documentation, license and releases.

## Install via MMRL

1. Install [MMRL](https://github.com/MMRLApp/MMRL), or any MMRL compatible client. KernelSU, APatch and Magisk are all supported.
2. Open **Repositories** and add this URL:
   ```
   https://vd171.github.io/VD-Modules/
   ```
3. The flashable VD171 modules appear in your list, ready to install and to update in place.

## The catalog

Everything VD171 maintains in public, grouped by what it is. Several modules are also listed in the official [KernelSU Modules](https://modules.kernelsu.org/) catalog.

### Flashable root modules

Installable and auto-updated through MMRL (above). WebUI-driven, for KernelSU, APatch and Magisk.

| Module | What it does | GitHub | XDA | KernelSU |
|---|---|---|---|---|
| **COPG-VD** | Spoofs your device into a coherent, consistent fingerprint (props, manufacturer, Play Integrity), whole-device with per-app scope, from a WebUI. | [Repo](https://github.com/VD171/COPG-VD) | [Thread](https://xdaforums.com/t/COPG-VD.4807698/) | [Listing](https://modules.kernelsu.org/en/modules/COPG-VD/) |
| **VD-Backup** | Full app and data backup and restore as root, driven entirely from a WebUI. | [Repo](https://github.com/VD171/VD-Backup) | [Thread](https://xdaforums.com/t/VD-Backup.4807267/) | [Listing](https://modules.kernelsu.org/en/modules/vdbackup/) |
| **VD-dropbear** | A standalone, configurable rooted SSH server (Dropbear). | [Repo](https://github.com/VD171/VD-dropbear) | [Thread](https://xdaforums.com/t/VD-Dropbear.4808524/) | [Listing](https://modules.kernelsu.org/en/modules/vddropbear/) |
| **VD-Installer** | Frictionless root sideload installer for single, batch and split APKs, with a Play Protect verifier toggle and install-source spoof, from a WebUI. | [Repo](https://github.com/VD171/VD-Installer) | [Thread](https://xdaforums.com/t/VD-Installer.4809504/) | [Listing](https://modules.kernelsu.org/en/modules/vdinstaller/) |
| **VD-Google** | WebUI module that reads your RCS, Google Wallet and Play Integrity attestations through root, in parity with the VD-Google app. | [Repo](https://github.com/VD171/VD-Google) | [Thread](https://xdaforums.com/t/VD-Google.4803837/) | [Listing](https://modules.kernelsu.org/en/modules/vdgoogle/) |

### System and stealth

| Module | What it does | GitHub | KernelSU |
|---|---|---|---|
| **deadhand** | Panic wipe: crypto-shreds your FBE keys and triggers a factory reset on a configurable key-hold. Ships disarmed and in dry-run. | [Repo](https://github.com/VD171/deadhand) | [Listing](https://modules.kernelsu.org/en/modules/deadhand/) |
| **vdantiroot-susfs** | A SUSFS LKM companion that hides root through SUSFS, with a reference configuration. | [Repo](https://github.com/VD171/vdantiroot-susfs) | n/a |

### Apps

| App | What it does | GitHub | XDA |
|---|---|---|---|
| **VD-Google** | The app build of VD-Google: reads your RCS, Google Wallet and Play Integrity attestations through root, in parity with its WebUI module. | [Repo](https://github.com/VD171/VD-Google) | [Thread](https://xdaforums.com/t/VD-Google.4803837/) |
| **VD-Infos** | A device method debugger that reads each item through every method that can read it and compares them side by side, with a bilingual catalog of the fleet. | [Repo](https://github.com/VD171/VD-Infos) | [Thread](https://xdaforums.com/t/VD-Infos.4097379/) |

### Firmware and kernel

For the Motorola Edge 60 Neo (vienna, XT2509-1).

| Repository | What it is | GitHub | XDA |
|---|---|---|---|
| **vienna-firmware** | Stock firmware for the Motorola Edge 60 Neo. | [Repo](https://github.com/VD171/vienna-firmware) | [Thread](https://xdaforums.com/t/guide-rooting-how-to-root-motorola-60-edge-neo-5g-xt2509-1-vienna.4798267/) |
| **vienna-kernel-source** | Kernel source for the device (MT6878). | [Repo](https://github.com/VD171/vienna-kernel-source) | [Thread](https://xdaforums.com/t/guide-rooting-how-to-root-motorola-60-edge-neo-5g-xt2509-1-vienna.4798267/) |
| **vienna-kernel-build** | A reproducible build pipeline for the vienna kernel. | [Repo](https://github.com/VD171/vienna-kernel-build) | [Thread](https://xdaforums.com/t/guide-rooting-how-to-root-motorola-60-edge-neo-5g-xt2509-1-vienna.4798267/) |

### Datasets and tools

These are maintained by **[@VictorGabriel7Dev](https://github.com/VictorGabriel7Dev)**.

| Project | What it is | GitHub |
|---|---|---|
| **build.prop** | A dataset of real Pixel `build.prop` fingerprints, by **[@VictorGabriel7Dev](https://github.com/VictorGabriel7Dev)** (fork of [@T3SL4](https://github.com/0x11DFE)'s Pixel-Props/build.prop). | [Repo](https://github.com/VictorGabriel7Dev/build.prop) |
| **mtproto-store** | Use Telegram as an unlimited object store, from a tiny Go CLI, by **[@VictorGabriel7Dev](https://github.com/VictorGabriel7Dev)**. | [Repo](https://github.com/VictorGabriel7Dev/mtproto-store) |

### Engine and distribution

| Project | What it is | GitHub |
|---|---|---|
| **VDLiveUpdate** | The flashless, incremental, content-addressed self-update engine (VDLU) embedded into the flashable modules. | [Repo](https://github.com/VD171/VDLiveUpdate) |
| **VD Modules** | This repository: the MMRL / WebUI-X catalog and the live VDLU feed. | [Repo](https://github.com/VD171/VD-Modules) · [VDLU feed](https://github.com/VD171/VD-Modules/tree/vdlu-feed) |

## How updates reach you

The flashable modules embed [VDLiveUpdate](https://github.com/VD171/VDLiveUpdate), a flashless self-update engine. This repository hosts its **live feed** on the orphan `vdlu-feed` branch: a signed `manifest.json` and content-addressed blobs per module. An installed module pulls only the delta and updates itself in place, with no reflash. The MMRL index and the VDLU feed are published together on every release.

## AI agents

This repository is a static MMRL feed: its index and per-module metadata live as JSON under [`json/`](json/) and are served from `https://vd171.github.io/VD-Modules/`. An AI agent or any MMRL-compatible client can read that feed directly to list the modules and resolve the latest release of each, with no scraping. Each module documents its own headless contract in its repository.

## Documentation

- **[Architecture](docs/ARCHITECTURE.md)**: how this repository and its MMRL feed are built, validated and published.
- **[MMRL](https://github.com/MMRLApp/MMRL)**: the client that consumes this repository.

## See also

- **[COPG-VD](https://github.com/VD171/COPG-VD)**: global device fingerprint and Play Integrity spoofing, whole-device with per-app scope and a WebUI.
- **[VD-Backup](https://github.com/VD171/VD-Backup)**: full app and data backup and restore as root, driven entirely from a WebUI.
- **[VD-dropbear](https://github.com/VD171/VD-dropbear)**: a standalone, configurable rooted SSH server (Dropbear).
- **[VD-Google](https://github.com/VD171/VD-Google)**: your Google services (RCS, Wallet, Play Integrity attestations), read on your device through root.
- **[VD-Installer](https://github.com/VD171/VD-Installer)**: a frictionless root sideload installer for single, batch and split APKs, with a Play Protect verifier toggle and install-source spoofing.
- **[VD-Infos](https://github.com/VD171/VD-Infos)**: a device method debugger that reads each item through every method that can read it and compares them side by side.
- **[VDLiveUpdate](https://github.com/VD171/VDLiveUpdate)**: a flashless, incremental self-update engine embedded into KernelSU/APatch/Magisk modules.
- **[deadhand](https://github.com/VD171/deadhand)**: a panic wipe that crypto-shreds FBE keys and factory-resets on a configurable key-hold.
- **[vdantiroot-susfs](https://github.com/VD171/vdantiroot-susfs)**: a SUSFS LKM companion that hides root through SUSFS.
- **[vienna-firmware](https://github.com/VD171/vienna-firmware)**: stock firmware for the Motorola Edge 60 Neo (vienna).
- **[vienna-kernel-source](https://github.com/VD171/vienna-kernel-source)**: kernel source for the Motorola Edge 60 Neo (vienna).
- **[vienna-kernel-build](https://github.com/VD171/vienna-kernel-build)**: a reproducible build pipeline for the vienna kernel.
- **[build.prop](https://github.com/VictorGabriel7Dev/build.prop)** by **[@VictorGabriel7Dev](https://github.com/VictorGabriel7Dev)**: a dataset of real Pixel `build.prop` fingerprints (fork of [@T3SL4](https://github.com/0x11DFE)).
- **[mtproto-store](https://github.com/VictorGabriel7Dev/mtproto-store)** by **[@VictorGabriel7Dev](https://github.com/VictorGabriel7Dev)**: use Telegram as an object store from a tiny Go CLI.

## Related

- [RootDetected](https://t.me/RootDetected) on Telegram.
- The VD-Infos [catalog](https://github.com/VD171/VD-Infos/blob/main/CATALOG.md) ([Portuguese](https://github.com/VD171/VD-Infos/blob/main/CATALOG.pt.md)).

## Contacts

- https://vd171.ru
- https://vd.priv8.ru
- https://vd171.github.io/VD-Modules/
- **Telegram:** @VD_Priv8 https://t.me/VD_Priv8
- **Channel:** @Priv8_VD https://t.me/Priv8_VD
- **Discord:** @VD.Priv8 https://discord.com/users/1296831918989639721
- **E-mail:** vd.priv8@pm.me
- **XDA-Developers:** @VD171 https://xdaforums.com/m/vd171.4699873/
- **GitHub:** @VD171 https://github.com/VD171

## License

**GNU GPL-3.0-or-later**. See [LICENSE](LICENSE). This covers the repository itself. Each project in the catalog carries its own license, noted in its repository.

## Trademarks

VD Modules is an independent, unofficial project. "KernelSU", "APatch", "Magisk", "MMRL", "Android", "Google", "Pixel", "Motorola" and related names and logos are trademarks of their respective owners. VD Modules is not affiliated with, endorsed by, or sponsored by any of them.

## Tags

`android` `root` `kernelsu` `apatch` `magisk` `mmrl` `kernelsu-modules` `modules` `module-repository` `catalog` `webui` `susfs` `ssh` `backup` `sideload` `attestation` `firmware` `kernel` `motorola` `edge-60-neo` `vienna` `pixel` `copg` `vd171`

---

📣 **Join the channel for updates:** @Priv8_VD https://t.me/Priv8_VD
