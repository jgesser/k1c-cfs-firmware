# K1C + CFS firmware 2.3.5.34: layer counter, bed temperature, bed mesh view and rear fan display fixes

Four small fixes for the Creality K1C with the CFS upgrade kit, firmware 2.3.5.34.
The first two are regressions of the CFS firmware line: the published
[K1_Series_Klipper](https://github.com/CrealityOfficial/K1_Series_Klipper) code does not have them.
The third works around a CFS-era interaction with the printer's closed-source `web-server`.
The fourth is also in the published code.

| Problem | Cause | Fix | Report |
|---|---|---|---|
| The current layer is shown doubled (layer 1000 of 500) | `record_layer_info()` counts every layer marker; Creality Print writes two per layer. The single-marker lock from public fw 1.3.3.5 ([b003d41e](https://github.com/CrealityOfficial/K1_Series_Klipper/commit/b003d41e6db3081d4c9658067ed18add84366316)) was lost | `virtual_sdcard.py` | [#17](https://github.com/CrealityOfficial/K1_Series_Klipper/issues/17) |
| Every print waits for the bed to cool down to about 55 °C before starting, then heats it up again | `CX_NOZZLE_CLEAR` falls back to `default_bed_temp` (50) because `START_PRINT` calls it without `BED_TEMP`; the nozzle wipe then waits for the bed to be within 5 °C of 50 | `custom_macro.py` | [#18](https://github.com/CrealityOfficial/K1_Series_Klipper/issues/18) |
| The bed mesh graph in the web interface is scrambled (wrong positions, `NaN`, values like 8563) | Klipper drops the indentation of the mesh rows whenever it rewrites the `SAVE_CONFIG` block without measuring again; the CFS `auto_addr` module does that at every Klipper start, and the interface after a print with calibration. The `web-server` (closed source) only parses the indented format | `configfile.py` | — |
| The screen and the web interface show the rear (chamber) fan at 0 % while it runs | `[temperature_fan chamber_fan]` and `[output_pin fan1]` drive the same pin (`PC0`); the `web-server` reads the case fan from `output_pin fan1`, which only changes with `SET_PIN`, not when the temperature fan sets the speed | `temperature_fan.py` | — |

Tested on one K1C + CFS with firmware 2.3.5.34: PLA cube started with the bed at 70 °C.
The bed stayed at 70 °C through the preparation (start to print temperatures in 3 min 41 s
instead of 4 min 51 s, without the cool-down and reheat), the nozzle wipe worked normally,
and the layer counter went 1, 2, 3, ... matching the Z height. After the `configfile.py` fix, the
mesh rows keep their indentation across Klipper restarts and the graph shows the real mesh.
The mesh itself was always correct: only the graph was affected.
After the `temperature_fan.py` fix, with the chamber at 46 °C and `chamber_fan` at 100 %,
`output_pin fan1` and the case fan value of the `web-server` (`caseFanPct`) read 100 instead of 0.
Each new speed of `chamber_fan` (on above 37 °C, off below 33 °C with the default target of 35 °C) is set on
`output_pin fan1` too, not only on its own pin object: in the MCU each of them drives `PC0` with its own software PWM,
and `fan1` left at a speed between 0 and 100 % keeps toggling the pin whatever `chamber_fan` sets.
As in the stock firmware, an `M106 P1` (fan speed on the screen) then stays until the next new speed of `chamber_fan`,
and the screen shows it.
`END_PRINT` (`gcode_macro.cfg`) no longer sends `M107 P1`: in the stock firmware it did nothing (`output_pin fan1`
already read 0, so the `SET_PIN` was skipped) and the fan ran until the chamber was at 33 °C; with the fix it would
really stop the fan at the end of a hot (ABS) print. Instead it starts `[delayed_gcode rear_fan_off]`, which sends
`M107 P1` 30 min later unless a print is running, for days when the chamber does not cool down to 33 °C.
The fan feedback (`fan_feedback` `fan1_speed`) cannot show this: it read 0 rpm with the rear fan running.

## Repository layout

This repository follows the printer's own filesystem, not the layout of Creality's
`K1_Series_Klipper` repository: every file sits at the same path it has on the printer,
relative to `/`. The files were copied read-only over SSH from a K1C + CFS running
firmware 2.3.5.34, so a file at `usr/share/klipper/klippy/extras/custom_macro.py` here goes
to `/usr/share/klipper/klippy/extras/custom_macro.py` on the printer.

Each file is first committed exactly as copied from the printer (`Import original ...`), and each fix is a
separate commit, so `git log -p` shows exactly what changed.

| Path in this repository | Path on the printer | Content |
|---|---|---|
| `usr/data/printer_data/config/*.cfg` | `/usr/data/printer_data/config/` | Klipper configuration and macros (unchanged, for reference) |
| `usr/share/klipper/klippy/extras/custom_macro.py` | `/usr/share/klipper/klippy/extras/` | Bed temperature fix |
| `usr/share/klipper/klippy/extras/virtual_sdcard.py` | `/usr/share/klipper/klippy/extras/` | Layer counter fix |
| `usr/share/klipper/klippy/configfile.py` | `/usr/share/klipper/klippy/` | Bed mesh view fix |
| `usr/share/klipper/klippy/extras/temperature_fan.py` | `/usr/share/klipper/klippy/extras/` | Rear fan display fix |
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
   ssh root@<printer-ip> "sha256sum /usr/share/klipper/klippy/extras/custom_macro.py /usr/share/klipper/klippy/extras/virtual_sdcard.py /usr/share/klipper/klippy/configfile.py /usr/share/klipper/klippy/extras/temperature_fan.py"
   ```

   Expected:

   ```
   6873f7e7296462072d6bff0c531adcec0f9c92bfb32b245075ef7c9e0858d830  custom_macro.py
   e1354dac12671983af1c12bed2b0d70762237d041f0e74c51a173a5adc47c86f  virtual_sdcard.py
   230f37d5c3d4ccb28daf4d698ac05fd2002d667de46a49daa21ff17dea3084af  configfile.py
   8dd3ee9606d842543ef1057c29c3241e314a1a7f9a833d1c1b7266dc3ea2c6f3  temperature_fan.py
   ```

   If they differ, do not copy the files; apply the changes from the commits by hand instead.
3. With the printer idle, copy the files and restart Klipper. The `umask 022` matters: Klipper inherits
   it from the SSH session (which uses 077) and would otherwise save `printer.cfg` readable by root only.

   ```sh
   E=/usr/share/klipper/klippy/extras
   ssh root@<printer-ip> "cat > $E/custom_macro.py" < usr/share/klipper/klippy/extras/custom_macro.py
   ssh root@<printer-ip> "cat > $E/virtual_sdcard.py" < usr/share/klipper/klippy/extras/virtual_sdcard.py
   ssh root@<printer-ip> "cat > /usr/share/klipper/klippy/configfile.py" < usr/share/klipper/klippy/configfile.py
   ssh root@<printer-ip> "cat > $E/temperature_fan.py" < usr/share/klipper/klippy/extras/temperature_fan.py
   ssh root@<printer-ip> "umask 022; /etc/init.d/S55klipper_service restart"
   ```

A firmware update will probably overwrite these files; apply them again afterwards.

## Reverting

Copy the original files back the same way and restart Klipper. Each original is in the commit that added the file:

```sh
for f in usr/share/klipper/klippy/extras/custom_macro.py usr/share/klipper/klippy/extras/virtual_sdcard.py usr/share/klipper/klippy/configfile.py usr/share/klipper/klippy/extras/temperature_fan.py; do
  git show $(git log --diff-filter=A --format=%h -- $f):$f > $(basename $f)
done
```

Reinstalling the firmware or a factory reset also restores them.

## License

The files come from Creality's firmware, which is based on [Klipper](https://github.com/Klipper3d/klipper)
and distributed under the GNU GPL v3. See [COPYING](COPYING).
