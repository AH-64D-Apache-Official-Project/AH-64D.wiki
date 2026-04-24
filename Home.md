> # :heavy_exclamation_mark: This page is outdated, please see [here](https://ah-64d-apache-official-project.github.io)

# AH-64D Apache — Wiki Home

Welcome to the AH-64D Apache Official Project wiki. This is the central hub for player guides, system references, and frequently asked questions.

For full system documentation visit the **[Project Documentation Site](https://ah-64d-apache-official-project.github.io/)**.

---

## 📖 Contents

- [Getting Started](#getting-started)
  - [Installation](#installation)
  - [First-Time Setup](#first-time-setup)
  - [Starting the Aircraft](#starting-the-aircraft)
- [Keybinds](#keybinds)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Documentation Index](#documentation-index)

---

## Getting Started

### Installation

The recommended way to install the mod is via the Steam Workshop — required dependencies will be listed by Arma on launch.

[![Steam Workshop](https://img.shields.io/badge/Steam_Workshop-Install_Now-1b2838?style=for-the-badge&logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=1351428303)

Required dependencies:
- **CBA_A3**
- **ACE3**
- **Hatchet Interaction Framework**

> If installing outside the Workshop these will not be handled automatically — install them separately first.

---

### First-Time Setup

Before flying you must bind the **Cockpit Interact** control:

1. From the main menu go to **Options → Controls**
2. Set the **SHOW:** dropdown to **AH-64D Apache Official** (found under `=== Mods ===`)
3. Find **Crosshair Action** and bind it to your preferred key (default suggestion: `\`)
4. Press OK

> This can also be done from the in-game Esc menu without restarting.

This is the only mandatory binding. All other controls are optional but recommended as you gain familiarity with the aircraft.

---

### Starting the Aircraft

Quick-start engine sequence:

1. Set the **Rotor Brake Switch** to OFF
2. Turn the **Battery Switch** ON
3. Set **Eng 1 Start Switch** to Start
4. Wait for **Ng** to reach 23%
5. Move the **Power Lever** to Idle — wait until Ng stabilises at ~67.9%
6. Repeat steps 3–5 for **Engine 2**
7. Advance both **Power Levers to Fly** once ENG OIL PSI reaches 70 (approximately 1 minute after the second engine stabilises)

> For IHADSS symbology: turn on the battery, then start the APU. The HDU is stored in a container on the right panel behind the COM panel — click it to attach.

---

## Keybinds

Only the most essential bindings are listed here. See the [full keybinds reference](https://ah-64d-apache-official-project.github.io/keybinds.html) on the documentation site.

### Sighting

| Action | Default | Description |
|---|---|---|
| Sight Select HMD | `Shift + 1` | Switch active sight to HMD |
| Sight Select TADS | `Shift + 2` | Switch active sight to TADS |
| Sight Select FXD | `Shift + 3` | Switch active sight to FXD (fixed) |
| Sight Select FCR | `Shift + 4` | Switch active sight to FCR |

### Weapons

| Action | Default | Description |
|---|---|---|
| WAS M230 | `1` | Select/deselect M230 chaingun |
| WAS Rockets | `2` | Select/deselect rockets |
| WAS Missiles | `3` | Select/deselect Hellfires |
| Missile Advance | `Alt + F` | Cycle to next missile type |
| LRFD Second Detent | `G` (hold) | Activate laser rangefinder |

### FCR

| Action | Default | Description |
|---|---|---|
| FCR Mode GTM | `Shift + H` | Ground Tracking Mode |
| FCR Mode ATM | `Ctrl + H` | Air Tracking Mode |
| FCR Single Scan | `Shift + R` | Single radar scan |
| FCR Continuous Scan | `Ctrl + R` | Toggle continuous scanning |
| Next Target | `R` | Select next visible target |

### IHADSS / Symbology

| Action | Default | Description |
|---|---|---|
| Symbology Up | `Shift + B` | Cycle between transition and cruise modes |
| Symbology Down | `Ctrl + B` | Cycle between hover and bobup modes |
| Detach Cursor | `U` | Detach interact cursor from head movement |

### Cockpit

| Action | Default | Description |
|---|---|---|
| Cockpit Interact | `\` | Interact with switch/control under cursor |
| Move Head Left | `Ctrl + Num 4` | Look left around obstacle |
| Move Head Right | `Ctrl + Num 6` | Look right around obstacle |
| Move Head Up | `Ctrl + Page Up` | Look over dashboard |
| Move Head Down | `Ctrl + Page Down` | Look down at displays |

---

## Frequently Asked Questions

**How do I interact with cockpit switches?**
Use the **Cockpit Interact** keybind (default `\`) with the crosshair positioned over the switch.

**How do I re-arm the aircraft?**
The legacy re-arm menu has been replaced with the Arma 3 pylon system:
- **Eden Editor**: Right-click the helicopter → Attributes → Pylon Settings
- **In-game**: Use an ammo truck or ACE ammo container, then ACE-interact with the aircraft
- **Zeus Enhanced**: Edit loadouts via the Zeus interface

**How do I zoom with the PNVS?**
The PNVS (Pilot Night Vision System) does not support zooming — it is intended solely for flying. Zoom is available on the TADS (CPG only).

**Why can't weapons be assigned to the pilot?**
All weapons are currently coded for the CPG (Co-pilot/Gunner) due to Arma engine limitations. Weapons assigned to the pilot slot will revert to the CPG automatically.

**How do I set up HOTAS collective?**
1. Bind your controls to **Collective Raise (Analog)** and **Collective Lower (Analog)**
2. In Addon Options, select the **HOTAS FM** flight model option

**How do I set up keyboard/mouse collective?**
1. Bind your collective to the normal Raise and Lower settings
2. In Addon Options, select **Mouse** or **Keyboard** FM option

**The radar isn't working — how do I turn it on?**
- Continuous scan: `Ctrl + R` (Arma default binding)
- Single scan: `Shift + R` (mod custom binding)

**How do I get the Helmet Display Unit (HDU)?**
The HDU container is on the right panel, below the cockpit door handle, just behind the COM panel. Click it to attach/activate the HDU.

**My HDU has no symbology.**
The IHADSS requires AC and DC power. Turn on the battery, then start the APU — symbology will appear once the APU is running.

---

## Documentation Index

Full system documentation is hosted at **[ah-64d-apache-official-project.github.io](https://ah-64d-apache-official-project.github.io/)**.

| Section | Pages |
|---|---|
| **Getting Started** | [Welcome](https://ah-64d-apache-official-project.github.io/index.html) · [Glossary](https://ah-64d-apache-official-project.github.io/glossary.html) · [Mod Information](https://ah-64d-apache-official-project.github.io/mod-Information.html) · [FAQ](https://ah-64d-apache-official-project.github.io/faq.html) |
| **Mod Overview** | [Keybinds](https://ah-64d-apache-official-project.github.io/keybinds.html) · [Set-Up](https://ah-64d-apache-official-project.github.io/setup.html) · [Cockpit Overview](https://ah-64d-apache-official-project.github.io/cockpit.html) · [Logic Entities](https://ah-64d-apache-official-project.github.io/logicentities.html) · [Settings](https://ah-64d-apache-official-project.github.io/Settings.html) |
| **User Interface** | [Head Tracking Mode](https://ah-64d-apache-official-project.github.io/ui-headtracking.html) · [MPDs](https://ah-64d-apache-official-project.github.io/mpd.html) |
| **Startup / Shutdown** | [Startup](https://ah-64d-apache-official-project.github.io/startup.html) · [Shutdown](https://ah-64d-apache-official-project.github.io/shutdown.html) |
| **Aircraft MPDs** | [ENG](https://ah-64d-apache-official-project.github.io/mpd-eng.html) · [PERF](https://ah-64d-apache-official-project.github.io/mpd-perf.html) · [FLT](https://ah-64d-apache-official-project.github.io/mpd-flt.html) · [FUEL](https://ah-64d-apache-official-project.github.io/mpd-fuel.html) · [UTIL](https://ah-64d-apache-official-project.github.io/mpd-util.html) · [WCA](https://ah-64d-apache-official-project.github.io/mpd-wca.html) · [DMS & DTU](https://ah-64d-apache-official-project.github.io/mpd-dms.html) · [UFD](https://ah-64d-apache-official-project.github.io/ufd.html) |
| **Mission MPDs** | [ASE](https://ah-64d-apache-official-project.github.io/mpd-ase.html) · [FCR](https://ah-64d-apache-official-project.github.io/mpd-fcr.html) · [WPN](https://ah-64d-apache-official-project.github.io/mpd-wpn.html) · [TSD](https://ah-64d-apache-official-project.github.io/mpd-tsd.html) |
| **Flight Model** | [Helisim](https://ah-64d-apache-official-project.github.io/flight-model-helisim.html) |
| **Targeting** | [FCR](https://ah-64d-apache-official-project.github.io/targeting-fcr.html) · [Sighting Systems](https://ah-64d-apache-official-project.github.io/targeting-sights.html) |
| **Weapons** | [WAS Logic](https://ah-64d-apache-official-project.github.io/weapons-was.html) · [M230 Chaingun](https://ah-64d-apache-official-project.github.io/weapons-m230.html) · [Rockets](https://ah-64d-apache-official-project.github.io/weapons-rockets.html) · [Hellfires](https://ah-64d-apache-official-project.github.io/weapons-hellfire.html) |
| **Changelogs** | [v2.2.0](https://ah-64d-apache-official-project.github.io/changelogs-v2-2-0) · [v2.1.0](https://ah-64d-apache-official-project.github.io/changelogs-v2-1-0) · [v2.0.0](https://ah-64d-apache-official-project.github.io/changelogs-v2-0-0) · [Development](https://ah-64d-apache-official-project.github.io/changelogs-dev) |

---

*For support, questions, or to contribute to the wiki — join us on [Discord](https://discord.gg/rB6yDDy).*
