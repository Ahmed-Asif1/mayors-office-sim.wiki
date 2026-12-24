# Mayor's Office: Choice-Based City Simulator

[![Build, Test & Release (Windows)](https://github.com/Ahmed-Asif1/mayors-office-sim/actions/workflows/build.yml/badge.svg)](https://github.com/Ahmed-Asif1/mayors-office-sim/actions/workflows/build.yml)

A 12-month political city-management game written in **C++20** with **SFML 3.1.0** and an embedded **SQLite 3.54.1** database. You sit in City Hall, take two phone calls a month, sign directives, and find out what the city thinks in the next morning's paper.

![Mayor's Office Desk](https://raw.githubusercontent.com/Ahmed-Asif1/mayors-office-sim/main/docs/screenshots/office-desk.png)

| | |
| :--- | :--- |
| **Author** | Muhammad Ahmed (CMS 588722, BSCS16-B) |
| **Course** | Fundamentals of Computer Programming (CS-110), NUST |
| **Language** | C++20, CMake, Ninja |
| **Graphics / Audio** | SFML 3.1.0 (static build, vendored) |
| **Data** | SQLite 3.54.1 (embedded C source, compiled in) |
| **Content** | 48 events (16 timed Urgent calls), 152 choices, 12 portraits, 8 endings + Trophy Gallery, 3 saves |

## Quick start

```bat
build.bat
run.bat
```

Building produces three executables in `build\`:

| Executable | What it does |
| :--- | :--- |
| `MayorsOffice.exe` | The game. Needs its `assets` folder next to it. |
| `SeedCheck.exe` | Validates every event, choice, flag and gate in the seed data. |
| `SimBot.exe` | Plays 10,000 random terms and prints the ending distribution. |

The SFML libraries and the SQLite source are inside the repository, so there is nothing else to install beyond MSYS2 UCRT64, CMake and Ninja.

## What the game is

- **Public Approval**, **City Treasury**, your **Personal Cash** and a hidden **Corruption Heat** track drive everything.
- **Two callers a month** for 12 months, including **timed Urgent crisis calls** (15s countdown with immediate watch-tick alert cues), crimson **FOLLOW-UP** badges on story-chain callbacks, typewriter dialogue, and choices that plant flags to unlock or block later story arcs.
- **Tactile Brass Tax Regulator** (showing preset and monthly `% Pop` shift) and an **Executive Orders** manila folder (Public Rally / Backroom Deal on a 3-month cooldown with clear disabled status labels, plus Emergency Bond and Midnight Charter once unlocked), **Hot Off the Press** desk headline toasts, **borderless fullscreen with 2x crisp text**, **Blind Mode**, a 3-step Mayor's Briefing guide, live **Crisis Office** and **Breaking Newspaper** art swaps, three save slots (`Slot 1-3`), a broadsheet newspaper, a verdict-stamped **Past Terms** career ledger, and an **8-Ending Trophy Gallery** with clickable hint dossiers.
- **Eight endings** with contextual epilogue twists, from honest re-election to a federal indictment to a flight from the airport.

## Wiki pages

- [[Player Guide]] - how the stats, endings and controls work, plus a few survival tips.
- [[Modding Guide]] - add your own events and choices by editing SQL only.
- [[Architecture]] - how the rules, database and presentation layers fit together.
- [[Building and Testing]] - exact build commands, the test tools and CI.
- [[FAQ]] - short answers to the questions most likely to come up.

## Repository layout

```text
Mayor Game/
  include/          headers (no SFML in CityState.hpp)
  src/              implementations
  tests/            SeedCheck and SimBot
  assets/sql/       schema.sql and seed.sql
  assets/           fonts, textures, audio
  third_party/      embedded sqlite3 source + static SFML 3.1.0
  build.bat         configure, build, copy DLLs
```
