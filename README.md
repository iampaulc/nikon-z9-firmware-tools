# Nikon Z 9 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Gen 2 container decryption (`0x20` digest + `0x20` spaces + 3-table XOR), CRC-16 (`0x1021`) verification, and **Ghidra 12.2 C decompilation (44320 functions)** for the **Nikon Z 9** (`Z_9_0533.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **PARTIAL (READ-ONLY)** — Gen 2 (`0x00..0x20` header digest unverified for re-signing)
- **Processor**: `AARCH64:LE:64:v8A`
- **Firmware Tested**: `Z_9_0533.bin` (97.13 MB)
- **SHA-256**: `0ae5254917442c8f0375e7d97ffad99a01c9efc349c2398a5d08026a1e55d139`
- **Package CRC-16**: `0x8adb` (OK)
- **Modules**: `ex1990_051000.bi`, `_tpj01_0210.bin`, `eg1990_053300.bi`, `vr1990_010200.bi`, `_gst00_0017.bin`, `li1990_053300.bi`
- **Ghidra 12.2 Decompilation**: **44320 functions** exported (`decompiled/eg1990_053300.c.gz`).

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (`eg1990_053300.c.gz` + `functions_index.txt`) |
| `README.md` | Firmware summary, module map, and quick usage |

## Quick Usage

```bash
node open-camera-firmware.mjs info Z_9_0533.bin
node open-camera-firmware.mjs unpack Z_9_0533.bin unpacked/
```
