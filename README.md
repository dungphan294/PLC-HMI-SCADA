# PLC, HMI & SCADA — Saxion Advanced Control Systems

Coursework and project work from the **PLC Process Control & SCADA/HMI** module
(Saxion University of Applied Sciences, Advanced Control Systems, 2026–2027).

Two tracks, organised week by week:

| Track | Tooling | Target hardware |
| --- | --- | --- |
| [PLC programming](plc-codesys/) | CODESYS 3.5 SP15/SP16, IEC 61131-3 | Festo CECC-LK, Festo MPS / Festo educational setups |
| [HMI & SCADA](hmi-scada-ignition/) | Inductive Automation Ignition 8.1 (Perspective) | Ignition gateway + MySQL historian |

## What this repo demonstrates

**PLC / IEC 61131-3**

- All three programming languages used in anger: **ST**, **FBD** and **SFC**, mixed in one project
- Reusable **function blocks** with `CASE`-based state machines, `STRUCT`-typed command/status
  interfaces, timeouts and error/reset handling
- **Analog signal chain** built from scratch: scaling (ADC counts ↔ process values),
  4-sample moving-average filtering, trapezoidal ramp limiting, and a hand-written
  **incremental PID** controller on a 100 ms sample time — no library PID
- **SFC** with OR divergence/convergence (repeated cycles) and AND divergence/convergence
  (parallel pumping + centrifuge), plus exception branches
- **ISA-88 / IEC 61512** modular design: physical model (process cell → unit → equipment
  module → control module), procedural model, and the split into coordination /
  procedural / basic control
- **P&ID** reading and drawing with ISA symbols and tag conventions
- Real I/O on Festo hardware over **IO-Link**, with onboard panel I/O for buttons and LEDs

**HMI / SCADA**

- Ignition Perspective projects: **UDTs**, tag structures and bindings
- Templated **navigation and parameterisation** so one view serves many instances
- **Historian trends**, **alarming** and **role-based security**
- **Python scripting** and **report generation**, with a MySQL backing database

## Repository layout

```
plc-codesys/
  week01-boolean-io-start-stop/          Start/Stop logic from two panels, ST + FBD
  codesys-project-weeks02-06/            The cumulative CODESYS project for weeks 2–6
  week03-function-blocks-state-machines/ Cylinder function block, state diagram
  week04-isa88-process-design/           ISA-88 decomposition + P&ID of a glucose process
  week05-motor-control-pid/              Washing-machine motor control, filter/ramp/PID
  week06-sfc-washing-machine/            Full washing process in SFC
  week07-final-assignment-sorting-station/  Final exam assignment: Festo MPS sorting station

hmi-scada-ignition/
  week01-intro-ignition/                 Gateway setup, first Perspective views
  week02-udts-tags-bindings/             UDTs, tags, bindings
  week03-navigation-parameterisation/    Navigation, parameterised views
```

## Week index

### PLC programming

| Week | Topic | What I built |
| --- | --- | --- |
| [1](plc-codesys/week01-boolean-io-start-stop/) | Boolean I/O, first CODESYS project | Start/Stop motor control from a local panel and an HMI, in both ST and FBD, with and without panel dominance |
| [2](plc-codesys/codesys-project-weeks02-06/) | Analog I/O and functions | Scaling functions `ScaleInputSE` / `ScaleOutputSE`, analog I/O in FBD |
| [3](plc-codesys/week03-function-blocks-state-machines/) | Function blocks, state diagrams, UDTs | `fb_Cylinder` — reusable cylinder control FB: `CASE` state machine, `STRUCT` command/status, 500 ms sensor debounce, 3 s timeout → error state, reset |
| [4](plc-codesys/week04-isa88-process-design/) | ISA-88 and P&ID | ISA-88 decomposition and P&ID of a glucose conditioning process, drawn with ISA equipment symbols and tags |
| [5](plc-codesys/week05-motor-control-pid/) | Motor control, filtering, PID | Three-program structure (`InputControl` / `MotorControl` / `OutputControl`) in FBD, with `Filter4`, `Trapezoidal`, `Select` and a hand-written `PIDController` |
| [6](plc-codesys/week06-sfc-washing-machine/) | Sequential Function Chart | `WashingProcess` — full wash cycle in SFC driving the week 5 programs: fill, 10× CW/CCW cycle (OR divergence), parallel drain + centrifuge (AND divergence) |
| [7](plc-codesys/week07-final-assignment-sorting-station/) | Final assignment | `SortingProcess` — Festo MPS sorting station: classifies cups by colour and material into three chutes, with exception handling, buffer-full pause, counters, LED feedback and a digital-twin visualisation |

### HMI & SCADA

| Week | Topic |
| --- | --- |
| [1](hmi-scada-ignition/week01-intro-ignition/) | Ignition gateway install, project setup, introduction to Perspective |
| [2](hmi-scada-ignition/week02-udts-tags-bindings/) | UDTs, tag structures, bindings; MySQL connection |
| [3](hmi-scada-ignition/week03-navigation-parameterisation/) | Navigation and parameterised views |
| 4 | Trends, alarms and security *(tutorial work done in the gateway; no separate export kept)* |
| 5 | Scripting and reporting *(tutorial work done in the gateway; no separate export kept)* |

## Opening the files

**CODESYS** — install CODESYS 3.5 (SP15 or later) plus the Festo CECC package, then:

- `*.projectarchive` — `File ▸ Project Archive ▸ Extract Archive…` (includes the device
  description and libraries, so this is the one to use if you have no Festo package installed)
- `*.project` — open directly
- `*.xml` / `*.export` — `Project ▸ Import PLCopenXML…` / `Import…`, to pull the POUs into
  an existing project. Useful for reading the source without any device set up.

**Ignition** — install Ignition 8.1, then restore a gateway backup with
`Config ▸ Backup/Restore ▸ Restore` and point it at the `.gwbk` file.

## A note on what is here

This repository holds **my own work**: CODESYS projects and exports, my written reports and
architectural documents, the diagrams I drew, and my Ignition gateway backups. Lecture slides,
assignment briefs and the course textbook are Saxion teaching material and are deliberately
left out; each week's README describes the assignment in my own words instead.

Student: **Van Dung Phan** (546821)
