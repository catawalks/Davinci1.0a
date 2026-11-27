# da Vinci 1.0a, printer 2 (bowden)

Copied from printer 1's config in the repo root. It has the same board, motors, modified bed and geometry, but the extruder is moved off the X carriage into the case and feeds the hotend through a bowden tube. It has a BLTouch, like printer 1.

Every value that still needs checking is marked `P2-TODO` in the config files. To list them:

```
grep -n P2-TODO *.cfg
```

## Changes from printer 1

| Setting | Printer 1 | Printer 2 |
|---|---|---|
| MCU serial | printer 1's ID | placeholder, set it to this board's ID |
| pressure_advance | 0.105 | 0.5 (bowden starting guess) |
| retract_length / speeds | 0.806 mm at 10 mm/s | 4.0 mm at 25 mm/s (starting guess) |
| BLTouch x/y offset | 37.75 / 5.52 | 0 / 0 until measured |
| BLTouch z_offset | 0.559 (saved) | 0.0 until PROBE_CALIBRATE |
| PID, input shaper, meshes | saved | PID copied as a starting point; no shaper, no meshes |
| Test_P* pin sensors | present | not copied |

These stay the same as printer 1: rotation_distance (same drive gear), speed and acceleration limits, axis travel, Z max of 193 (bed mod), homing, fans, thermistor curves, and the switch sensors.

## Bring-up order

1. Flash Klipper the same way as printer 1 and set `serial:`.
2. **Thermistor check:** the board's 1k hotend pullup was measured on printer 1 (the community config's 4.7k is wrong). Printer 2's V6 thermistor is unknown, so printer 1's hand-fitted `DaVinci_e0` curve may not fit it. Before printing, check it against a K-type thermocouple at room temperature, about 100 °C and printing temperature, and refit the curve if it's off, the same way printer 1's was made.
3. **Bed:** do the bed mod first. Z max of 193 assumes it.
4. Home X, then Y, then Z, the same way as printer 1.
5. **Extruder:** with the tube off, extrude 10 mm to check the direction (`dir_pin`). Then run a 100 mm test to check `rotation_distance`.
6. **Probe:** measure the BLTouch offsets, check `mesh_min`/`mesh_max` against them, then run `PROBE_CALIBRATE` and `SAVE_CONFIG`.
7. Run `PID_CALIBRATE` for the extruder and bed, then `SAVE_CONFIG`.
8. Tune pressure advance and retraction for the bowden tube.
9. Run the input shaper test. Only raise `max_velocity`/`max_accel` once its results allow it; the lighter carriage should help.
10. Check the filament runout sensor still reads after it moves into the case with the extruder.
