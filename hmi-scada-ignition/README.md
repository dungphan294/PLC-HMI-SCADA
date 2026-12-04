# HMI & SCADA — Ignition

HMI and SCADA work in **Inductive Automation Ignition 8.1** (Perspective), with a MySQL
database behind it for the historian and reporting.

Each week's work is a **gateway backup** (`.gwbk`) — a full snapshot of the gateway at the
end of that week, so each one contains everything built up to that point: projects, views,
tags, UDTs, alarm and historian configuration, database connections and scripts.

| Week | Topic | Snapshot |
| --- | --- | --- |
| [1](week01-intro-ignition/) | Gateway install and setup, introduction to Perspective | 2026-11-10 |
| [2](week02-udts-tags-bindings/) | UDTs, tag structures, bindings; MySQL connection | 2026-11-23 |
| [3](week03-navigation-parameterisation/) | Navigation and parameterised views | 2026-11-29 |
| 4 | Historian trends, alarming and role-based security | *in the gateway; no separate export kept* |
| 5 | Python scripting and report generation | *in the gateway; no separate export kept* |

## Restoring a backup

1. Install **Ignition 8.1** (the free trial gateway is enough — it resets every 2 hours
   but can be reset indefinitely).
2. Open the gateway web interface at `http://localhost:8088`.
3. `Config ▸ System ▸ Backup/Restore ▸ Restore`, select the `.gwbk` file.

The gateway restarts with the projects, tags and configuration from that week in place.

### Database

Weeks 2 onwards use a **MySQL** connection for tag history and reporting, through the
MySQL Connector/J JDBC driver. After restoring a backup you will need to point the
database connection at your own MySQL instance under
`Config ▸ Databases ▸ Connections` and supply your own credentials — the ones in the
backup refer to a local development database that does not exist on your machine.

## Topics covered across the five weeks

**Tags and data modelling** — **UDTs** (user-defined types) so one tag definition covers
every instance of a device, parameterised with the instance's own addresses; tag folder
structure; and the full range of **bindings** (tag, expression, property, query) to get data
onto a screen without scripting.

**Screen design** — **navigation** between views with a consistent shell, and
**parameterised views** so a single view definition serves many pieces of equipment, taking
the device as a parameter instead of being copied per device.

**Operational features** — the **tag historian** and trend components; **alarming** with
priorities, acknowledgement and notification; and **role-based security**, so operators,
engineers and viewers see and can do different things.

**Scripting and reporting** — Python (Jython) scripting for the cases bindings cannot cover,
including gateway and client event scripts and tag write functions, plus **report generation**
against the historian database.
