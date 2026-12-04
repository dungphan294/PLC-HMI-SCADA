# Week 5 — Motor control: scaling, filtering, ramping and PID

**Goal:** set up a structured project that controls the drum motor of a washing machine —
and build the whole analog signal chain by hand rather than pulling blocks out of a library.

## The control problem

The motor setpoint switches between three values, selected by two digital inputs
(`ix_Motor`, `ix_Centrifuge`):

| `ix_Motor` | `ix_Centrifuge` | Setpoint |
| --- | --- | --- |
| 0 | — | 0 rpm (idle) |
| 1 | 0 | 40 rpm (fixed washing speed) |
| 1 | 1 | 0–1200 rpm, variable (centrifuge speed from the HMI slider) |

Around that:

- **Ramp limiting** — acceleration and deceleration capped at **120 rpm/s** by a trapezoidal
  function, with the step per PLC cycle set by `riw_StepMaximum`
- **Filtering** — every analog input through a **4-PLC-cycle moving average**
- **PID control** — the setpoint is compared with the actual velocity every **Ts = 100 ms**;
  the error feeds a PID controller (P = 800, I = 500, D = 20) written from scratch, *not* the
  library block
- **Scaling** — inputs scaled from ADC counts to rpm, and the PID output scaled back to the
  motor driver's input range
- **Simulated feedback** — a switchable simulated velocity so the loop can be tuned without
  the rig

## I/O configuration

| Direction | Variable | Type | Range |
| --- | --- | --- | --- |
| AI | `riw_HMISetVARVelocity` | WORD | 0…65535 → 0…1200 rpm (centrifuge setpoint) |
| AI | `iw_ActualVelocity` | WORD | 0…65535 → 0…1500 rpm (tacho, 0–10 V) |
| AI | `riw_HMISimulatedVelocity` | WORD | 0…1500 rpm, simulated feedback |
| AI | `riw_StepMaximum` | WORD | Acceleration / deceleration step |
| AO | `ow_MotorVelocity` | WORD | 0…1500 rpm → 0…65535 (0–10 V to the driver) |
| DI | `ix_Motor` | BOOL | Motor on/off |
| DI | `ix_Centrifuge` | BOOL | FALSE: 40 rpm · TRUE: HMI setpoint |
| DI | `rix_HMISimulate` | BOOL | FALSE: real tacho · TRUE: simulated feedback |

## Project structure

The assignment required the project to be split into three FBD programs, each composed of
functions and function blocks:

```
Begin       InputControl    scale + filter both analog inputs;
                            select real or simulated velocity feedback
Processing  MotorControl    Selection → Trapezoidal → PIDController,
                            triggered every 100 ms (BLINK + R_TRIG)
End         OutputControl   scale the PID output (rpm) back to DAC counts
```

## Function blocks and functions written

| POU | Language | What it does |
| --- | --- | --- |
| `Filter4` | ST | Moving average of the last 4 samples |
| `Trapezoidal` | ST | Ramps the setpoint by `StepUp` / `StepDown` per trigger, so the rate of change stays inside 120 rpm/s |
| `PIDController` | ST | Incremental PID, gains scaled ×1000 to stay in integer maths, with output clamping |
| `Select` | FBD | 3-input / 2-selector multiplexer built from two library `SEL` blocks |
| `ScaleInputSE` / `ScaleOutputSE` | ST | Reused from week 2 |

`Select` truth table:

| `Sel1` | `Sel2` | Out |
| --- | --- | --- |
| 0 | 0 | `In3` |
| 0 | 1 | `In3` |
| 1 | 0 | `In2` |
| 1 | 1 | `In1` |

## Visualisation

A screen with a line graph plotting actual velocity, setpoint velocity and simulated velocity
together, plus controls and indicators for every input and the program controls — which is
what makes it possible to see the ramp and the PID response rather than guess at them.

## Files

- `[546821 - Van Dung Phan] PLC Exercice 4 washing machine motor control.docx` — my submitted
  report: specification, block diagram, folder structure, and the full ST source of every
  function block with explanation
- Source: `InputControl`, `MotorControl`, `OutputControl`, `Filter4`, `Trapezoidal`,
  `PIDController`, `Select` in
  [`../codesys-project-weeks02-06/`](../codesys-project-weeks02-06/)
