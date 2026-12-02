# cDownloader

> [!WARNING]
> **Work in Progress (WIP)** — This repository is currently under active development. Source code, builds, installers, and documentation are not yet finalized and are subject to change.

**cDownloader** is a lightweight Windows (x64) download manager engineered for near-zero background resource usage, built in Rust with a native desktop UI and a headless `aria2c` download engine.

---

## Overview & Goals

- **Ultra-Low Footprint:** Ephemeral desktop UI head paired with headless `aria2c` and a one-shot completion hook so closing the window leaves minimal or zero background overhead.
- **Direct, Batch & Torrent Support:** Supports HTTP/HTTPS direct links, BitTorrent / magnet links, and multi-part package grouping.
- **Automated Post-Download Extraction:** Automatically detects multi-part archive completion and extracts via 7-Zip / UnRAR when all parts finish.
- **Clean Windows Packaging:** Single x64 installer via Inno Setup 6.

---

## Status

🚧 **Under construction** — Core architecture and features are actively being built and tested. Releases and usage instructions will be added once the initial build stabilizes.
