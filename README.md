# K1C + CFS firmware files (2.3.5.34)

Files copied unmodified from a Creality K1C with the CFS upgrade kit
(DWIN firmware 2.3.5.34, rooted through the on-screen menu), read-only over SSH.
Paths mirror the printer's filesystem.

The first commit is the original, untouched state. Every later commit is a change.

## Original files

| Printer path | Purpose |
|---|---|
| `/usr/data/printer_data/config/*.cfg` | Klipper configuration and macros |
| `/usr/share/klipper/klippy/extras/custom_macro.py` | `CX_ROUGH_G28`, `CX_NOZZLE_CLEAR`, `default_bed_temp` |
| `/usr/share/klipper/klippy/extras/virtual_sdcard.py` | Print execution and layer counting |
| `/usr/share/klipper/klippy/extras/box.py` | CFS wrapper (4 lines, the real code is a compiled `.so`) |

Not included: the timestamped `printer-YYYYMMDD_*.cfg` auto backups and compiled modules (`*.so`, `*.pyc`).
