# fujifilm-x-t4-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T4** (`FWUP0024.DAT`, v2.18).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T4** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0024.DAT` (v2.18, 51.28 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `853d273b5603d3a2b93493f0ebd6a762b0b4b6bdc70317777775ae5f8ed93bc5` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0x1021000` | `0x12910c4` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x5c0274.bin` | `0x5c0274` | 32-bit | `0x1e0f000` | `0x1e1de60` | 1 | `decompiled/stream_01_0x5c0274.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0024.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0024.DAT
node open-camera-firmware.mjs unpack FWUP0024.DAT unpacked/
```
