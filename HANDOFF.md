# Session Handoff — Panasonic Lumix DMC-FZ100

Point any AI agent or developer to `HANDOFF.md` + `FZ100_MODDING_BLUEPRINT.md`.

## Verified State
- **Bit-for-Bit Decryption & Re-signing**: Verified via `lumix_fw_tool.mjs` (SHA-256: `df73bd8e1f9f0faf948ca76ed49912cb92ca8781109969ca6cdd19819a3ed3e6`).
- **Extracted Partitions**: All **15 partitions** in `decrypted_partitions/`.
- **Full C Decompilation**: **13 444 functions** (99.83% clean, 579 020 lines) in `decompiled/fz100_program_all.c` + `decompiled/functions_index.txt` (base VMA `0x7b800000`).

## Quick Commands
```bash
node lumix_fw_tool.mjs info FZ100V13.bin
node lumix_fw_tool.mjs decrypt FZ100V13.bin FZ100V13_DECRYPTED.bin
node lumix_fw_tool.mjs scan FZ100V13_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FZ100V13_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack FZ100V13_DECRYPTED.bin decrypted_partitions FZ100_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FZ100_MOD_DEC.bin FZ100_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fz100_program.elf auto
```
