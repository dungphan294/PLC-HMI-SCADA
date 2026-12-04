# HMI Week 2 — UDTs, tags and bindings

**Goal:** stop building screens tag by tag. Model the equipment once as a type, instantiate
it, and bind screens to the type.

## What this week covered

**UDTs (user-defined types).** A UDT defines the tag structure of a kind of device once —
its members, data types, alarms, history settings and scaling — and every physical device
becomes an *instance* of it. The instance supplies parameters (an address offset, a device
name), and the members resolve against them. Change the type and every instance follows,
which is the difference between maintaining one definition and maintaining fifty copies.

**Tag structure.** Organising tags into folders that mirror the plant rather than the I/O
list, and choosing between OPC tags, memory tags, expression tags and derived tags.

**Bindings.** Getting data onto a screen declaratively:

- **Tag bindings** — a component property follows a tag
- **Indirect tag bindings** — the tag path is built at runtime from a parameter, which is what
  makes one view work for many devices
- **Expression bindings** — a calculated value, with transforms (map, format, expression) on
  the way to the property
- **Property bindings** — one component property following another
- **Query bindings** — a property fed from a SQL query

**Database.** Set up the **MySQL** connection through the MySQL Connector/J JDBC driver,
which the historian and the reporting work in later weeks build on.

## Snapshot

`Ignition-dungpv_Ignition-backup-20261123-0604.gwbk` — gateway backup including the week 1
work plus this week's UDTs, tags, bindings and the database connection.

> The database connection in this backup points at a local development MySQL instance.
> After restoring, repoint it under `Config ▸ Databases ▸ Connections` with your own
> credentials.
