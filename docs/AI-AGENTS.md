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

# AI agents and the VD Modules feed

VD Modules is a static MMRL repository, not an app, so an AI agent or any MMRL compatible client reads it directly as JSON, with no scraping, no WebUI and no human in the loop.

## The contract

The feed is published to GitHub Pages at `https://vd171.github.io/VD-Modules/` and lives in the repository under [`json/`](https://github.com/VD171/VD-Modules/tree/main/json):

- `json/modules.json` is the index served to MMRL clients, the list of every flashable VD171 module with its metadata and the resolved latest release of each.
- `json/config.json` is the repository descriptor (name, description, the rolling window size), the source of truth the index is built from.
- `modules/<id>/update.json` mirrors a single module's version list, and `modules/<id>/<ver>.zip` is the flashable asset for each retained version.

Read `modules.json` to enumerate the modules and resolve each module's latest `versionCode` and `zipUrl`, with no need to touch the HTML.

## The VDLU feed

The flashable modules self-update through [VDLiveUpdate](https://github.com/VD171/VDLiveUpdate). This repository also hosts the live VDLU feed on the orphan `vdlu-feed` branch, a signed `manifest.json` plus content-addressed blobs per module, served byte for byte from the same Pages site. An installed module pulls only the delta. The feed is read-only to clients, agents consume it, they do not write it.

## Rules for an agent

- Read the JSON, never scrape the Pages HTML.
- Each catalog module documents its own headless contract in its own repository, see that module's `docs/AI-AGENTS.md`.
- The feed is append-only and forward-only, a lower `versionCode` never supersedes a higher one.
- A change from an AI agent meets the same review bar as any other, build release, lose nothing, loosen nothing.

---

> _This documentation was generated with Claude (Anthropic) and is maintained by VD171. Corrections and improvements are welcome, see [the README](../README.md)._
