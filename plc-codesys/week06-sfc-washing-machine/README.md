# Week 6 — Sequential Function Chart

**Goal:** combine the sub-languages of IEC 61131-3 in one project — an SFC sequence on top
of the FBD programs and ST function blocks from week 5.

## Process flow

A basic washing machine:

1. **Fill** — on `ix_Start`, take in water for **5 s**
2. **Wash** — repeat **10 ×**: turn CW 5 s → wait 2.5 s → turn CCW 5 s → wait 2.5 s.
   The completed cycles are counted and displayed through an analog variable `Cycles`.
   Default motor speed is 40 rpm.
3. **Drain and centrifuge** — pump the water out for **30 s**. **In parallel**, the centrifuge
   starts 5 s after the pump and runs for 20 s with the motor turning clockwise.
4. **Wait for release** — the process then waits until `ix_Start` is released, and only runs
   again when it is pressed afresh.

## SFC structure — the point of the exercise

- The wash cycle uses a **single (OR) divergence–convergence**: one branch is taken per
  iteration, and the chart loops back until the cycle count is reached.
- The drain and centrifuge phase uses a **double (AND) divergence–convergence**: both branches
  run simultaneously and the chart only continues when both have finished.

Getting these two constructs right — and seeing the difference between *choosing* a branch
and *running branches in parallel* — is what the assignment is for.

## I/O configuration

| Direction | Variable | Type | Meaning |
| --- | --- | --- | --- |
| DI | `ix_Start` | BOOL | Start the process (NO contact) |
| DI | `ix_Stop` | BOOL | FALSE: stop, all outputs 0 · TRUE: start allowed (NC contact) |
| DI | `ix_Simulate` | BOOL | FALSE: real tacho · TRUE: simulated feedback |
| AI | `iw_CentVelocity` | WORD | Centrifuge setpoint, 0…65535 → 0…1200 rpm |
| AI | `iw_ActualVelocity` | WORD | Tacho feedback, 0…65535 → 0…1500 rpm |
| AI | `riw_MaxCycle` | WORD | Maximum number of wash cycles, 0…1000 |
| DO | `ox_Motor` | BOOL | Motor on |
| DO | `ox_CW` / `ox_CCW` | BOOL | Motor direction clockwise / counter-clockwise |
| DO | `ox_Water` | BOOL | Water intake valve open |
| DO | `ox_Pump` | BOOL | Drain pump on |
| DO | `ox_Centrifuge` | BOOL | Centrifuge speed on |
| AO | `ow_MotorVelocity` | WORD | Motor speed to the driver |
| AO | `row_ActualVelocity` | WORD | Actual speed as a process value, for the HMI |

## Approach

Built the SFC on its own first and debugged the sequence in simulation, so that the timing
and the divergence/convergence behaviour were right in isolation. Only then wired it to the
week 5 `InputControl` / `MotorControl` / `OutputControl` programs and their function blocks,
renaming variables where the two naming schemes collided — so the wash sequence commands a
real, ramped, PID-controlled motor instead of just setting a boolean.

A visualisation shows the controls, indicators, cycle count and the relevant process data.

## Files

- `[546821 - Van Dung Phan] Exercice 5.docx` — my submitted report: process flow, SFC charts,
  I/O configuration and explanation
- Source: `WashingProcess` (SFC) in
  [`../codesys-project-weeks02-06/`](../codesys-project-weeks02-06/)
