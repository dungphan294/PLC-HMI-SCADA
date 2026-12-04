# Week 1 — Boolean I/O and Start/Stop control

**Goal:** get a CODESYS project talking to a Festo educational setup, declare its digital
I/O with meaningful names, and implement a Start/Stop motor control sequence operated from
two separate control panels — once in Structured Text and once in Function Block Diagram.

## I/O configuration

| Direction | Variable | Type | Meaning |
| --- | --- | --- | --- |
| IN | `ix_Start` | BOOL | Start from the cabinet (NO contact) |
| IN | `ix_Stop` | BOOL | Stop from the cabinet (NC contact) |
| IN | `hmi_Start` | BOOL | Start from the HMI (NO contact) |
| IN | `hmi_Stop` | BOOL | Stop from the HMI (NC contact) |
| IN | `ix_Key` | BOOL | Safety / thermal key switch (latching NO contact) |
| OUT | `ox_Contact` | BOOL | Motor contactor — 0 = open, 1 = closed |
| OUT | `ox_Led` | BOOL | Motor-on indicator LED |

## What I built

**Exercise 0 — first setup.** Worked through the *First Steps with CODESYS* guide to get the
device configuration and communication interface right, and declared the setup's inputs and
outputs with meaningful names. (`project/Tutorial.project`, `project/Exercise0.project`)

**Exercise 1a — symmetrical Start/Stop from two locations.** The classic relay circuit with a
seal-in (holding) contact, which keeps the motor energised after the Start button is released.
In PLC terms this is a Set/Reset: the motor stays on until a Stop command arrives. The
maintained key switch keeps the circuit energised without being held. Implemented twice —
once in ST, once in FBD — to show the same logic in both languages.

**Exercise 1b — Start/Stop with panel dominance.** A variation that gives priority to one
control location. `ix_Stop` is the master stop; `hmi_Stop` only affects the HMI. With
`hmi_Stop` active the cabinet Start still runs the motor — but because `ix_Start` is a
momentary button, it has to be held. Again in both ST and FBD.

The comparison between 1a and 1b is the point of the exercise: how the position of a contact
in the seal-in path decides which panel wins.

## Files

- `report/[546821 - Van Dung Phan] Exercise1.docx` — my submitted report: the assignment,
  the I/O lists, screenshots of all four programs and the explanation of the dominance behaviour
- `project/Exercise1.projectarchive` — the CODESYS project archive (extract via
  *File ▸ Project Archive ▸ Extract Archive…*)
- `project/Exercise0.project`, `project/Tutorial.project` — the first-steps setup projects
