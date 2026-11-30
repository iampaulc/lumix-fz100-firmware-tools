# Panasonic Lumix DMC-FZ100 — Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-FZ100
- **SoC / CPU**: Venus Engine FHD (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: µITRON
- **Firmware**: `FZ100V13.bin` (v1.31, `11322880` bytes / `0xacc600`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `01508eeb2787dc9027ade2fbde38294d` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `df73bd8e1f9f0faf948ca76ed49912cb92ca8781109969ca6cdd19819a3ed3e6`
- **SDRAM Load Address (VMA)**: `0x7b800000`
- **Ghidra 12.2 C Decompilation**: **13 444 functions** (**99.83% clean**, 579 020 lines, 14.05 MB) in `decompiled/fz100_program_all.c`

---

## 2. Partition Table (15 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x558000` (5472 KB) | `0x00010000` |
| `02` | `storage` | `0x55c600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x55c600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x55e600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x560600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x563600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x568600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x578600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x5a0600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x7e0600` | `0x280000` (2560 KB) | `0x00888000` |
| `11` | `ninsho_fc1` | `0xa60600` | `0x4000` (16 KB) | `0x01298000` |
| `12` | `ninsho_fc2` | `0xa64600` | `0x14000` (80 KB) | `0x0129c000` |
| `13` | `frame_pack` | `0xa78600` | `0x50000` (320 KB) | `0x012b4000` |
| `14` | `avchd_info` | `0xac8600` | `0x4000` (16 KB) | `0x01304000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: FZ100 v1.31 ===
Partitions: 15
Program VMA (detected): 0x7b800000
Free Code Cave (0xFF) : 0x5460d0..0x557fff (71.8 KB)
  DMC-          -> 0xff10:"DMC-FZ100", 0x3cce50:"DMC-GF1"
  .upd          -> 0x4307c7:"A:\\FZ100e.upd", 0x4307d4:"A:\\FZ100.upd"
  .AHX          -> 0x4307df:"\\FZ100.AHX", 0x4307eb:"\\FZ100E.AHX"
  FIRMWARE.BIN  -> 0x3dd399:"B:\\FIRMWARE.BIN", 0x3dd3a9:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x3dd37b:"{B:\\ROMDATA.BIN", 0x3dd38a:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x3a1caf:"{B:\\SETUP.ADJ", 0x3a1cbd:"A:\\SETUP.ADJ"
  .RW2          -> 0x39f327:".RW2", 0x4032b6:".RW2", 0x4036e9:".RW2"
  .RAW          -> 0x39f32d:".RAW", 0x4032bc:".RAW", 0x4036ef:".RAW"
  AVCHD         -> 0x38de10:"{AVCHD_ROOT", 0x38e4f5:"{\\PRIVATE\\AVCHD", 0x38e4fc:"\\AVCHD"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x1069c8
```
