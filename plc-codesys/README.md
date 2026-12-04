# PLC programming — CODESYS

IEC 61131-3 programming in CODESYS 3.5 on Festo hardware (CECC-LK compact PLC,
Festo educational setups and the Festo MPS sorting station).

Weeks 2 to 6 build on each other inside **one** CODESYS project, so that project lives
in [`codesys-project-weeks02-06/`](codesys-project-weeks02-06/) rather than being
duplicated per week. Each week folder holds that week's report, diagrams and design work,
and points at the POUs in the shared project.

| Week | Folder | Languages |
| --- | --- | --- |
| 1 | [week01-boolean-io-start-stop](week01-boolean-io-start-stop/) | ST, FBD |
| 2–6 | [codesys-project-weeks02-06](codesys-project-weeks02-06/) | ST, FBD, SFC |
| 3 | [week03-function-blocks-state-machines](week03-function-blocks-state-machines/) | ST |
| 4 | [week04-isa88-process-design](week04-isa88-process-design/) | — (design only) |
| 5 | [week05-motor-control-pid](week05-motor-control-pid/) | FBD + ST |
| 6 | [week06-sfc-washing-machine](week06-sfc-washing-machine/) | SFC + FBD + ST |
| 7 | [week07-final-assignment-sorting-station](week07-final-assignment-sorting-station/) | SFC + FBD + ST |

## Naming conventions used throughout

Variable prefixes follow the course standard, extended for the remote I/O of the
final assignment:

| Prefix | Meaning |
| --- | --- |
| `ix_` / `ox_` | Onboard digital input / output |
| `iw_` / `ow_` | Analog input / output word |
| `rix_` / `rox_` / `row_` | Remote I/O via the IO-Link master |
| `hmi_` | Written by the visualisation |
| `x_` `b_` `w_` `d_` `t_` `m_` | BOOL, BYTE, WORD, DINT, TIME, message |

Every POU header carries a one-line description plus student number and name.
