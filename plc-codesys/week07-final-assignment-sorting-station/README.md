# Week 7 (final assignment) — Festo MPS sorting station

The exam assignment for the module: a complete CODESYS program **with visualisation** for an
assigned Festo Modular Production System workstation, designed to ISA-88 and handed in
together with an architectural overview document.

**Station:** Festo MPS Pick and Sorting Station (manual 8046391)
**PLC:** Festo CECC-LK, CODESYS 3.5 SP15, `MainTask` at 20 ms
**Station I/O:** over the IO-Link master (`%IX400` / `%QX400`); the control panel on the
onboard I/O (`%IX0` / `%QX0`)

## What the station does

Cups enter a conveyor and are stopped by a stopper while the belt keeps running. Three
sensors then determine the cup type, and only then is the cup released. Two electric
deflectors guide it into one of three chutes:

| Cup type | Sensor condition | Chute |
| --- | --- | --- |
| Metal | `I4 AND I5 AND I6` | 1 (deflector 1) |
| Red | `I4 AND I5 AND NOT I6` | 2 (deflector 2) |
| Other | `I4 AND NOT I5 AND NOT I6` | 3 (end of belt) |

## Functional requirements met

- Cup held at the stopper, classified, then released
- **Automatic pause when a chute is full** — belt stopped, stopper activated, warning on both
  the visualisation screen and the onboard panel LEDs. The chute must be emptied by hand
  before the system continues; restart from the screen or the Start button.
- **Four exceptions identified and handled** as explicit branches in the main sequence
  (see below)
- **Per-type counters** for successfully sorted cups — a counter only increments once the cup
  has actually reached its chute, and decrements again if the cup ends in `Error_2`
- Process state fed back through the control-panel LEDs
- Start / Stop / Pause / Reset behaving coherently
- Visualisation showing system status, speed trend, warning lamps and counters

## I/O configuration

| Address | Variable | Festo pin | Meaning |
| --- | --- | --- | --- |
| `%IX0.0` | `ix_Start` | panel | Start button |
| `%IX0.1` | `ix_Stop` | panel | Stop button (NC) |
| `%IX0.2` | `ix_Key` | panel | Key switch |
| `%IX0.3` | `ix_Reset` | panel | Reset button |
| `%IX400.0` | `rix_Detection` | I0 | Cup at start of belt (fork light barrier) |
| `%IX400.1` | `rix_Deflector1_FB` | I1 | Deflector 1 extended |
| `%IX400.2` | `rix_ChuteSensor` | I2 | Chute full (retro-reflective sensor over all chutes) |
| `%IX400.3` | `rix_Deflector2_FB` | I3 | Deflector 2 extended |
| `%IX400.4` | `rix_DetectWorkpiece` | I4 | Cup at stopper (fork light barrier) |
| `%IX400.5` | `rix_DetectWorkpieceNotBlack` | I5 | Cup not black (diffuse sensor) |
| `%IX400.6` | `rix_DetectWorkpieceMetal` | I6 | Cup metallic (inductive sensor) |
| `%QX0.0` | `ox_Start_LED` | panel | Start LED |
| `%QX0.1` | `ox_Reset_LED` | panel | Reset LED |
| `%QX0.2` | chute-full indication | panel | Chute full LED |
| `%QX0.3` | `ox_Actuator_Error` | panel | Deflector error LED |
| `%QX400.0` | `rox_Conveyor_Belt` | Q0 | Conveyor forward |
| `%QX400.1` | `rox_Deflector1` | Q1 | Extend deflector 1 |
| `%QX400.2` | `rox_Deflector2` | Q2 | Extend deflector 2 |
| `%QX400.3` | `rox_Retract_Stopper` | Q3 | Retract stopper |
| `%QW300` | `row_Speed` | AO | Motor speed, 0–4095 = 0–1500 rpm |

## ISA-88 design

One process cell, one unit (U01), four equipment modules, each built from control modules of
one sensor or actuator apiece. CM tags follow IEC 81346 (B = sensor, M = motor).

| EM | Contents |
| --- | --- |
| **EM01 Feed and detect** | B00 cup at belt start, B04 cup at stopper, B05 not-black, B06 metallic, ST01 stopper |
| **EM02 Conveyor drive** | M01 belt motor, SC01 speed controller (`PIDController` + `Filter4` + `Trapezoidal`) |
| **EM03 Sorting** | DF1 deflector 1 (metal), DF2 deflector 2 (red), each with feedback input |
| **EM04 Buffers** | B02 chute-full sensor |

Each module talks only to its parent, and only control modules touch physical I/O. SC01 has
no I/O of its own — it drives the motor through M01.

**Control types:**

| ISA-88 control type | Where it lives |
| --- | --- |
| Coordination control | `PLC_PRG` — calls all modules every 20 ms, turns Start / Stop / Reset into SFC commands (`SFCInit`, `SFCPause`) |
| Procedural control | `SortingProcess` (SFC) — "sort one cup": detect, classify, deflect, store, count |
| Basic control | Scaling, filtering, ramp, speed loop, chute-full timer, error timeouts |

**Procedural model:** procedure *sort cups by material and colour* → unit procedure
`SortingProcess` → operations *feed and detect, classify, deflect, store and count, handle
exceptions* → phases, which are the SFC steps `Detect`, `Wait1`, `Transition`,
`Metal` / `Red` / `Other`, `*_Count`, `Stop` and the error steps.

**Coordination states:** Idle, Running, Paused, Held, Error, with Holding / Restarting /
Aborting as transient states. In Idle, Held and Error the belt is off and the stopper closed;
in Paused the SFC holds its step. From Held: empty the chute and press Start. From Error:
press Reset to return to Idle.

**Modes:** Auto (`ix_Auto`) runs the belt at 1500 rpm; Manual uses the HMI set speed and
blocks a start below 1100 rpm (`SpeedWarning`).

## Exceptions handled

| # | Condition | Response | Recovery |
| --- | --- | --- | --- |
| 1 | No cup reaches the stopper within 10 s | Belt off, error set | Reset |
| 2 | Deflector does not extend within 1 s | Belt off, error set, deflector-error LED | Reset |
| 3 | Cup does not reach its chute in time | Belt off, error set, counter decremented | Reset |
| 4 | A chute is full (2 s TON on the chute sensor) | Return to Init, chute-full warning on screen and LED | Empty the chute, press Start |

## Software architecture

All three IEC 61131-3 languages in one project. Programs are organised into folders
`Begin` (inputs) → `Processing` (logic) → `End` (outputs).

| POU | Kind | Language | ISA-88 role | What it does |
| --- | --- | --- | --- | --- |
| `PLC_PRG` | Program | FBD | Coordination | Calls the other programs, drives Start/Reset LEDs, chute-full `TON` (2 s) |
| `InputControl` | Program (Begin) | FBD | Basic | Scales `row_Speed` and `hmi_SetVelocity` to rpm, filters both with `Filter4` |
| `MotorControl` | Program (Processing) | FBD | Basic | `Selection` → `Trapezoidal` → `PIDController`, sampled every 100 ms; sets `SpeedWarning` |
| `SortingProcess` | Program (Processing) | SFC + 7 ST actions | Procedural | The sorting sequence, error steps and per-type counters |
| `OutputControl` | Program (End) | FBD | Basic | PID output (rpm) → DAC counts → `row_Speed` (`%QW300`) |
| `Filter4` | Function block | ST | Basic | Moving average of the last 4 samples |
| `PIDController` | Function block | ST | Basic | Incremental PID, gains ×1000, output limits, runs on `TsTrigger` |
| `Trapezoidal` | Function block | ST | Basic | Ramps the setpoint by `StepUp` / `StepDown` per trigger |
| `ScaleInputSE` | Function | ST | Basic | ADC counts → process value |
| `ScaleOutputSE` | Function | ST | Basic | Process value → DAC counts, clamped to 0…`MaxResolution` |
| `Selection` | Function | ST | Coordination | Picks the belt speed from Start, Stop and Auto |
| `GVL` | Global variable list | — | I/O image | All physical I/O and HMI variables |

Library blocks used: `BLINK` (100 ms sample clock), `R_TRIG` (one trigger per sample),
`TON` (chute-full delay).

**Reuse:** `Filter4` is instantiated twice, `ScaleInputSE` serves both analog inputs, and the
three SFC sorting branches repeat the same step pattern (sort → count → error).

## Speed loop and PID tuning

Signal path:

```
row_Speed, hmi_SetVelocity
  → WORD_TO_DINT → ScaleInputSE (0–1500 rpm over 4095 / 65535 counts) → Filter4
  → Selection (Start = ix_Moving AND NOT SpeedWarning; Stop; Auto; set speed; 0; 1500)
  → Trapezoidal (+40 / −50 rpm per 100 ms)        = Setpoint
  → Error = Setpoint − Filtered_Speed
  → PIDMotor (limits 0–1500 rpm, triggered every 100 ms by BLINK 50/50 ms + R_TRIG)
  → ScaleOutputSE (0–1500 rpm → 0–4095) → DINT_TO_WORD → row_Speed (%QW300)
```

The PID is the **incremental form**, calculating in `DINT`, so gains are entered ×1000:

```
y[k] = y[k-1] + ( KP·(e[k] − e[k-1]) + KI·e[k] + KD·(e[k] − 2·e[k-1] + e[k-2]) ) / 1000
```

Tuning results, simulated at 1000 rpm:

| Gains KP / KI / KD | At 1100 rpm | At 1500 rpm |
| --- | --- | --- |
| 750 / 450 / 20 (first attempt) | Oscillates between 1087 and 1114 rpm | Pushed against the 1500 rpm limit; settled after 5.9 s |
| 500 / 500 / 0 | 1 rpm overshoot, settled after 3.4 s | Settled after 4.4 s |
| **200 / 500 / 0 (chosen)** | **No overshoot, settled after 3.2 s** | **No overshoot, settled after 4.2 s** |

The loop stays stable while `KP + KI/2 + 2·KD < 1000`; the first set gave 1015 and oscillated.
`KI` below roughly 400 leaves a small steady-state offset, from integer rounding.

**Honest limitation:** `Filtered_Speed` is the PLC's own command read back rather than a
measured speed, so the loop has not yet been tested against a real mechanical load. Likewise
the full "digital twin" visualisation (requirement 6) was not finished — the screen shows the
speed trend, warning lamps, controls and counters, but not an animated model of the station.

## Files

```
report/
  Final assignments Sorting station.docx              architectural overview (source)
  [546821 - Van Dung Phan] Final assignments Sorting station.pdf   as handed in
project/
  FinalAssignment.project                             the CODESYS project
  FinalAssignment.export                              CODESYS export of all POUs
diagrams/
  ISA88_Sorting_station.drawio                        source for the ISA-88 diagrams
  ISA88_Sorting_station-physical-model.png            physical model of unit U01
  ISA88_Sorting_station-commnication.png              communication hierarchy
  ISA88_Sorting_station-state-diagram.png             coordination state diagram
  Process_flow_chart_simple.drawio                    source for the flow charts
  Process_flow_chart_simple_main.png                  main sorting sequence
  Process_flow_chart_simple_no_cup.png                exception 1
  Process_flow_chart_simple_error_deflector.png       exception 2
  Process_flow_chart_simple_error_chute.png           exception 3
  Process_flow_chart_simple_chute_full.png            exception 4
```

## Diagrams

**ISA-88 physical model of unit U01** — green = unit, blue = equipment module,
orange = control module, grey = passive equipment:

![ISA-88 physical model](diagrams/ISA88_Sorting_station-physical-model.png)

**Communication hierarchy** — each module talks only to its parent; dashed arrows are the
only paths to physical I/O:

![Communication hierarchy](diagrams/ISA88_Sorting_station-commnication.png)

**Coordination state diagram of U01:**

![State diagram](diagrams/ISA88_Sorting_station-state-diagram.png)

**Main sorting sequence:**

![Main flow chart](diagrams/Process_flow_chart_simple_main.png)
