# Panasonic Lumix DMC-FZ100 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (13 444 functions / 579 020 lines of C)** for the **Panasonic Lumix DMC-FZ100** (Venus Engine FHD (MN103S / AM33), µITRON RTOS) — powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key as DMC-TZ6 & DMC-FZ45).
  - MD5 verified (`@0x040`): `01508eeb2787dc9027ade2fbde38294d`.
  - Roundtrip verified: `SHA-256 = df73bd8e1f9f0faf948ca76ed49912cb92ca8781109969ca6cdd19819a3ed3e6`.
- **Full C Decompilation Included (`decompiled/fz100_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM base **`0x7b800000`** (`mn10300:LE:32:default`).
  - **13 444 functions** decompiled (**99.83% clean**, **579 020 lines of C**, ~14.05 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 15 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fz100_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x7b800000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all functions |
| `decrypted_partitions/` | All 15 extracted partitions + `partitions.json` |
| `FZ100V13.bin` / `FZ100V13_DECRYPTED.bin` | Official & decrypted v1.31 firmware images |
| `FZ100_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info FZ100V13.bin
node lumix_fw_tool.mjs decrypt FZ100V13.bin FZ100V13_DECRYPTED.bin
node lumix_fw_tool.mjs scan FZ100V13_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FZ100V13_DECRYPTED.bin decrypted_partitions
```
