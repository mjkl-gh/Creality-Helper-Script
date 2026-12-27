# M191 minimal chamber temperature

`M191` sets the chamber target (`S`) and, optionally, the temperature at which the
print is allowed to start (`MIN_S`). Until `MIN_S` is reached the print stays paused
while the bed heats the chamber; once it is reached the print resumes automatically
and heating continues toward `S` in the background. Abort with `STOP_CHAMBER_HEAT`
(`CONTINUE=1` skips the wait instead of cancelling).

```
M191 S45 MIN_S30   ; start printing at 30°C, keep heating to 45°C in the background
M191 S45           ; classic behaviour: wait for the full 45°C before starting
```

`MIN_S` defaults to `S`, so callers that only pass `S` keep waiting for the full
target. `MIN_S` may not exceed `S`. The old `SET_CHAMBER_START` / persisted start
offset (fixed −15°C) is gone; use an explicit `MIN_S` instead.

## OrcaSlicer setup

The K1 Max has no active chamber heating, so keep **"Activate chamber temperature
control" unset** in the filament preset and let the start gcode pass both values:

- Filament preset → Chamber temperature:
  - **Target** = the chamber temperature to heat towards (e.g. ASA `45`)
  - **Minimal** (`chamber_minimal_temperature`) = the temperature at which printing
    may start (e.g. ASA `30`)
- Machine preset → Machine start gcode, after `START_PRINT`:

```gcode
M191 S[overall_chamber_temperature] MIN_S[chamber_minimal_temperature]
```

- Machine preset → Machine end gcode:

```gcode
M141 S0
```

If **Minimal** is left at 0, printing starts immediately and the chamber still heats
toward the target in the background. With active chamber control unset Orca emits no
`M191`/`M141` of its own — the gcode above is what drives the macro.
