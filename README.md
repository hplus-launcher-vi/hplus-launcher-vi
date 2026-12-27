# hplus-launcher-vi v0.9.1 — Hotfix

General-purpose Windows x64 compatibility and translation runtime for Xbox Series (GDK) titles.

[Download for Windows x64](https://github.com/hplus-launcher-vi/hplus-launcher-vi/releases/download/v0.9.1/hplus-launcher-vi-0.9.1.zip) | [Release notes](https://github.com/hplus-launcher-vi/hplus-launcher-vi/releases/tag/v0.9.1) | [GPL-3.0 corresponding source](https://github.com/hplus-launcher-vi/hplus-launcher-vi/archive/v0.9.1.zip) | [Credits and build lineage](CREDITS.md)

> **No proprietary title files or copyrighted game assets are included.** You must supply your own legally owned Xbox Series (GDK) title directory.

## Installation

Extract the package to a new folder on an NTFS drive and open
larp-launcher.exe. Native Setup opens when the game files are not ready yet.
1. Select Choose Source Folder and pick the title files you legally own.
2. Check the install folder and free space, then select Prepare to Play.
   Setup creates larp.exe in the install folder.
3. Let setup finish the texture packs, then press Play.
Settings unlock once the game files are ready.

Saves, settings (`lmb.toml`), mods, artwork, and shader caches stay inside the extracted
install folder (`data/`, `mods/`, `cache-*`). The launcher and runtime keep their data
next to the executable instead of using `%LOCALAPPDATA%`.


## Source

The root workspace contains the runtime and shader baker. The desktop launcher is in [launcher](launcher/). The converter, texture baker, HAL and setup tools are in [tools](tools/). Run `git submodule update --init --recursive` before building the texture baker.

## Integrity and credits

`larp-frontier` is the base repository for `hplus-launcher-vi` and was built by [CuddlyBlanket](https://git.gtahub.st/cuddlyblanket/larp-frontier) under GPL-3.0-or-later. Additional v0.8.0 and v0.8.1 credits include **skodar** (NVIDIA Streamline Frame Generation), **Beer** (varied weather & raw reflection RR), **Vodka** (shader optimizations, fixes, KBM preset), **dualsense-ps5-compatibility / DualSense PS5 Parity / SAxense**, **RenoDX (`clshortfuse`)**, and community contributors (`alfredhermesthethird`, `EmanuelErnesto`, `plt-ops`, `Feroz`, `@Phantom`, `moistman7`, `clank`, `reium`, `dabiin`, `pawl`, `zecadinha`).

See [LICENSE](LICENSE), [CREDITS.md](CREDITS.md) and [THIRD-PARTY.txt](packaging/frontier-launcher/THIRD-PARTY.txt).
