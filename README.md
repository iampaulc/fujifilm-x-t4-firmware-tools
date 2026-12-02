# Fujifilm X-T4 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-T4** (Unknown, Type 6) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (XP5 Signed Setup Envelope)**
- **Firmware Tested**: `FWUP0024.DAT` (v2.18, 51.28 MB)
- **SHA-256**: `853d273b5603d3a2b93493f0ebd6a762b0b4b6bdc70317777775ae5f8ed93bc5`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0x1021000` | `0x12910c4` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x5c0274.bin` | `0x5c0274` | 32-bit | `0x1e0f000` | `0x1e1de60` | 1 | `decompiled/stream_01_0x5c0274.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0024.DAT
node open-camera-firmware.mjs unpack FWUP0024.DAT unpacked/
```
