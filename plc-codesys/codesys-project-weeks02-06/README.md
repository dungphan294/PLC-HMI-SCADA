# CODESYS project — weeks 2 to 6

The weekly exercises from week 2 onwards build on each other: week 5 reuses the scaling
functions from week 2, and week 6 drives the week 5 programs from an SFC. They therefore
live in a single CODESYS project rather than one project per week.

## Files

| File | Use |
| --- | --- |
| `Exercise2.projectarchive` | Full archive — device description and libraries included. **Start here.** Extract via *File ▸ Project Archive ▸ Extract Archive…* |
| `Exercise2.project` | The project itself, if the Festo CECC package is already installed |
| `Exercise2.xml` | PLCopenXML export of every POU — readable without any device setup, and importable into another project via *Project ▸ Import PLCopenXML…* |

## POUs, and the week each belongs to

| POU | Kind | Language | Week | Purpose |
| --- | --- | --- | --- | --- |
| `PLC_PRG` | Program | — | all | Entry point called by `MainTask` |
| `Exercise2_FBD` | Program | FBD | 2 | Analog I/O exercise |
| `ScaleInputSE` | Function | ST | 2 | ADC counts → process value |
| `ScaleOutputSE` | Function | ST | 2 | Process value → DAC counts, clamped |
| `Exercise3_FBD` | Program | FBD | 3 | Calls and tests the cylinder FB |
| `fb_Cylinder` | Function block | ST | 3 | Reusable cylinder control: `CASE` state machine, `STRUCT` command/status, debounce, timeout, error/reset |
| `Exercise4_FBD` | Program | FBD | 5 | Week 5 top level |
| `InputControl` | Program | FBD | 5 | Scales and filters the analog inputs; selects real or simulated feedback |
| `MotorControl` | Program | FBD | 5 | Setpoint selection → ramp → PID, sampled at 100 ms |
| `OutputControl` | Program | FBD | 5 | Scales the PID output back to DAC counts |
| `Filter4` | Function block | ST | 5 | 4-sample moving-average filter |
| `Trapezoidal` | Function block | ST | 5 | Ramp limiter — caps the rate of change to 120 rpm/s |
| `PIDController` | Function block | ST | 5 | Incremental PID written from scratch (P=800, I=500, D=20), not the library block |
| `Select` | Function | FBD | 5 | 3-input / 2-selector multiplexer built from two `SEL` blocks |
| `Selection` | Function | — | 5–6 | Setpoint selection helper |
| `MotorControl` + `WashingProcess` | Program | SFC | 6 | The wash sequence driving the week 5 programs |
| `WashingProcess` | Program | SFC | 6 | Fill → 10× CW/CCW cycle (OR divergence) → parallel drain + centrifuge (AND divergence) |
| `Final_Assignment`, `SortingProcess` | Program | SFC | 7 | Early work on the final assignment (finished version in `week07-…`) |

## Reading the source without CODESYS

`Exercise2.xml` is a plain PLCopenXML file — the ST bodies are readable as text:

```bash
grep -n -A40 '<pou name="PIDController"' Exercise2.xml
```
