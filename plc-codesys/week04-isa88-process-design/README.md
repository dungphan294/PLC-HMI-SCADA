# Week 4 — ISA-88 and P&ID

**Goal:** no PLC code this week. Read a process description, draw it as a proper P&ID with
ISA equipment symbols and tag conventions, and decompose it into ISA-88 modules.

## The process

A **glucose conditioning process** — a batch process described in prose, which has to be
turned into an engineering drawing and then into a control hierarchy.

## What I did

**P&ID.** Drew the process as a Piping and Instrumentation Diagram using the standard ISA
equipment symbols and instrument tag format (measured variable + function letters + loop
number), so every vessel, valve, pump and instrument on the drawing is identifiable without a
legend. (`PID_GlucoseConditioning_V201.drawio`)

**ISA-88 decomposition.** Overlaid the ISA-88 (IEC 61512) physical model on the same P&ID:

- **Process cell** — the whole glucose conditioning installation
- **Unit** — the part that carries out one major processing activity on one batch at a time
- **Equipment modules** — groups of equipment that perform a minor processing activity
  (dosing, heating, mixing, transfer)
- **Control modules** — individual valves, pumps, sensors and drives

(`PID_GlucoseConditioning_V201_ISA88.drawio`)

This is the groundwork for the final assignment, where the same decomposition is applied to
the sorting station and then mapped onto actual POUs — see
[week 7](../week07-final-assignment-sorting-station/).

## Why it matters

ISA-88 is what keeps a large control program from becoming a single unreadable program. The
split into *coordination control* (what runs when), *procedural control* (the recipe/sequence)
and *basic control* (the regulatory loops and interlocks underneath) maps directly onto the
POU structure in CODESYS.

## Files

- `PID_GlucoseConditioning_V201.drawio` — the P&ID
- `PID_GlucoseConditioning_V201_ISA88.drawio` — the same drawing with the ISA-88 physical
  model overlaid

Open both with [draw.io / diagrams.net](https://app.diagrams.net).
