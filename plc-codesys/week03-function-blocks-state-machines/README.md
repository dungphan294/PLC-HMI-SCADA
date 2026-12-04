# Week 3 — Function blocks, state diagrams and user-defined types

**Goal:** learn to write a reusable function block, drive it with a `CASE` state machine, and
package its interface in user-defined data types.

## The problem

Cylinders — pneumatic or hydraulic — are everywhere in industry, and their behaviour is
always much the same. Programming one from scratch each time is waste. So the deliverable is
a **function block** for a standard cylinder with a monostable valve and two feedback sensors,
which can simply be instantiated wherever a cylinder is needed.

## Required behaviour

- **Initialisation** — on power-up, emergency stop, or an `xInit` command, the cylinder is
  forced to its rest position, so the starting state is always known and safe.
- **Activation** — on `xActivate` the cylinder moves to its active position, confirmed by the
  position sensor. When `xActivate` is reset it returns to rest.
- **Movement complete** — a movement only counts as finished once the target position sensor
  has been continuously true for **500 ms**. This debounce stops sensor noise and contact
  bounce from being read as arrival.
- **Error handling** — if the target position is not reached within **3 s**, the FB enters an
  error state and raises `xError`. It stays there until `xReset` arrives.
- **Status reporting** — `xRest` and `xActive` report where the cylinder is.

## Interface

```
FUNCTION_BLOCK fb_Cylinder
VAR_INPUT
    inx_RestPositionFb   : BOOL;        // rest position feedback sensor
    inx_ActivePositionFb : BOOL;        // active position feedback sensor
    in_Command           : ST_Command;  // STRUCT: xInit, xActivate, xReset
END_VAR
VAR_OUTPUT
    qx_Activate          : BOOL;        // physical signal to the valve coil
    out_Status           : ST_Status;   // STRUCT: xRest, xActive, xError
END_VAR
```

Grouping the command and status signals into `STRUCT`s keeps the call site readable and means
adding a signal does not change every caller's signature.

## State machine

![State machine](State%20machine.png)

| State | Name | Description |
| --- | --- | --- |
| 0 | Initialize | Entry state on power-up |
| 50 | Idle / Rest | Cylinder at rest; waits for `xActivate` |
| 100 | Checking | Target sensor seen — wait for 500 ms continuous, then → 200; after 3 s → 900 |
| 200 | Activate | Cylinder confirmed at the active position |
| 900 | Error | Timeout; `xError` raised |
| 1000 | Reset | `xReset` received → back to Idle |

Timers are `TON` instances. The `CASE` statement starts in state 0 after a cold start.

A visualisation with the command buttons and status lamps was built so the FB can be
exercised by hand in simulation.

## Files

- `Exercise3.docx` — the exercise description with my state-machine design and transition
  conditions filled in
- `State machine.png` — the state diagram I drew
- Source: `fb_Cylinder` and `Exercise3_FBD` in
  [`../codesys-project-weeks02-06/`](../codesys-project-weeks02-06/)
