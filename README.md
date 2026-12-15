# K1C + CFS firmware 2.3.5.34: layer counter and bed temperature fixes

Two small fixes for the Creality K1C with the CFS upgrade kit, firmware 2.3.5.34.
Both are regressions of the CFS firmware line: the published
[K1_Series_Klipper](https://github.com/CrealityOfficial/K1_Series_Klipper) code does not have them.

| Problem | Cause | Fix | Report |
|---|---|---|---|
| The current layer is shown doubled (layer 1000 of 500) | `record_layer_info()` counts every layer marker; Creality Print writes two per layer. The single-marker lock from public fw 1.3.3.5 ([b003d41e](https://github.com/CrealityOfficial/K1_Series_Klipper/commit/b003d41e6db3081d4c9658067ed18add84366316)) was lost | `virtual_sdcard.py` | [#17](https://github.com/CrealityOfficial/K1_Series_Klipper/issues/17) |
| Every print waits for the bed to cool down to about 55 °C before starting, then heats it up again | `CX_NOZZLE_CLEAR` falls back to `default_bed_temp` (50) because `START_PRINT` calls it without `BED_TEMP`; the nozzle wipe then waits for the bed to be within 5 °C of 50 | `custom_macro.py` | [#18](https://github.com/CrealityOfficial/K1_Series_Klipper/issues/18) |

Tested on one K1C + CFS with firmware 2.3.5.34: PLA cube started with the bed at 70 °C.
The bed stayed at 70 °C through the preparation (start to print temperatures in 3 min 41 s
instead of 4 min 51 s, without the cool-down and reheat), the nozzle wipe worked normally,
and the layer counter went 1, 2, 3, ... matching the Z height.

## Repository layout

This repository follows the printer's own filesystem, not the layout of Creality's
`K1_Series_Klipper` repository: every file sits at the same path it has on the printer,
relative to `/`. The files were copied read-only over SSH from a K1C + CFS running
firmware 2.3.5.34, so a file at `usr/share/klipper/klippy/extras/custom_macro.py` here goes
to `/usr/share/klipper/klippy/extras/custom_macro.py` on the printer.

The first commit holds the original files as copied from the printer; each fix is a
separate commit, so `git log -p` shows exactly what changed.

| Path in this repository | Path on the printer | Content |
|---|---|---|
| `usr/data/printer_data/config/*.cfg` | `/usr/data/printer_data/config/` | Klipper configuration and macros (unchanged, for reference) |
| `usr/share/klipper/klippy/extras/custom_macro.py` | `/usr/share/klipper/klippy/extras/` | Bed temperature fix |
| `usr/share/klipper/klippy/extras/virtual_sdcard.py` | `/usr/share/klipper/klippy/extras/` | Layer counter fix |
| `usr/share/klipper/klippy/extras/box.py` | `/usr/share/klipper/klippy/extras/` | CFS wrapper (unchanged; the CFS logic is a compiled module) |

On the printer, `/usr/share/klipper` corresponds to the root of `K1_Series_Klipper`
(for example `klippy/extras/custom_macro.py` there).

`printer.cfg` is stored without its `SAVE_CONFIG` block (machine calibration and CFS unit IDs).
Timestamped `printer-*.cfg` backups and compiled modules (`*.so`, `*.pyc`) are not included.

## Applying

**At your own risk.** This needs root, which Creality says it does not support. Only use these files on
firmware 2.3.5.34: they replace whole files, and on another version they may remove other changes.

1. Enable root on the printer screen: Settings > Root account information, then accept the warning.
2. Check that your files are the same as the originals in this repository:

   ```sh
   ssh root@<printer-ip> "sha256sum /usr/share/klipper/klippy/extras/custom_macro.py /usr/share/klipper/klippy/extras/virtual_sdcard.py"
   ```

   Expected:

   ```
   6873f7e7296462072d6bff0c531adcec0f9c92bfb32b245075ef7c9e0858d830  custom_macro.py
   e1354dac12671983af1c12bed2b0d70762237d041f0e74c51a173a5adc47c86f  virtual_sdcard.py
   ```

   If they differ, do not copy the files; apply the changes from the commits by hand instead.
3. With the printer idle, copy the two files and restart Klipper:

   ```sh
   E=/usr/share/klipper/klippy/extras
   ssh root@<printer-ip> "cat > $E/custom_macro.py" < usr/share/klipper/klippy/extras/custom_macro.py
   ssh root@<printer-ip> "cat > $E/virtual_sdcard.py" < usr/share/klipper/klippy/extras/virtual_sdcard.py
   ssh root@<printer-ip> "/etc/init.d/S55klipper_service restart"
   ```

A firmware update will probably overwrite these files; apply them again afterwards.

## Reverting

Copy the original files from the first commit back the same way and restart Klipper:

```sh
FIRST=$(git rev-list --max-parents=0 HEAD)
git show $FIRST:usr/share/klipper/klippy/extras/custom_macro.py > custom_macro.py
git show $FIRST:usr/share/klipper/klippy/extras/virtual_sdcard.py > virtual_sdcard.py
```

Reinstalling the firmware or a factory reset also restores them.

## License

The files come from Creality's firmware, which is based on [Klipper](https://github.com/Klipper3d/klipper)
and distributed under the GNU GPL v3. See [COPYING](COPYING).
