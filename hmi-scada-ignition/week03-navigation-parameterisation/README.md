# HMI Week 3 — Navigation and parameterisation

**Goal:** turn a handful of screens into a navigable application, and build views that are
reused rather than duplicated.

## What this week covered

**Navigation.** Building a consistent application shell in Perspective — a page layout with
a persistent header and navigation, docked views for menus and alarm banners, and the page
configuration that maps URLs to views. Navigation actions on components, and passing state
between pages.

**Parameterisation.** The core idea of the week: a view takes **input parameters**, and
everything inside it resolves against them through indirect tag bindings. One
`PumpDetail` view with a `pumpName` parameter replaces twelve near-identical copies — and
when the detail screen needs a change, it is changed once.

Combined with the UDTs from week 2, this is what makes an Ignition project scale: the tag
structure is defined once as a type, and the screen is defined once as a parameterised view.

**Embedded views and flex repeaters.** Instantiating a parameterised view many times from a
dataset, so adding a device to the plant adds it to the overview screen without editing the
screen.

## Snapshot

`Ignition-dungpv_Ignition-backup-20261129-1626.gwbk` — gateway backup including weeks 1–2
plus this week's navigation shell and parameterised views.

> As in week 2, repoint the database connection at your own MySQL instance after restoring.
