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
| `SimBot.exe` | Runs 9,300 random + 700 targeted strategy runs (10,000 simulated terms) and prints the ending distribution. |

The SFML libraries and the SQLite source are inside the repository, so there is nothing else to install beyond MSYS2 UCRT64, CMake and Ninja.

## What the game is

- **Public Approval**, **City Treasury**, your **Personal Cash** and a hidden **Corruption Heat** track drive everything.
- **Two callers a month** for 12 months, including **timed Urgent crisis calls** (15s countdown with immediate watch-tick cues), crimson **FOLLOW-UP** badges on story callbacks, typewriter dialogue (`45.0f` chars/sec with punctuation pauses), and flags that unlock or block later story arcs.
- **Desk Tools & Modes:** A 5-notch **Brass Tax Regulator** (`% Pop` shift and hover budget preview), an **Executive Orders** folder (`Public Rally`, `Backroom Deal`, `Emergency Bond`, `Midnight Charter` with `1`-`4` hotkeys), clickable **Hot Off the Press** toasts (`2.0s` / `3.0s` urgent), **borderless fullscreen (`Full` / `Window`) with 2x crisp text**, **Blind Mode**, and the 3-step Mayor's Briefing.
- **Reactive Office & Archives:** Live **Crisis Office** and **Breaking Newspaper** art swaps, three save slots (`Slot 1-3`), a broadsheet newspaper, a verdict-stamped **Past Terms** career ledger (with 2-step `Confirm Clear?` protection), and an **8-Ending Trophy Gallery** with clickable hint dossiers.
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

---

# Player Guide

You have 12 months in office. Two callers reach your desk every month, and whatever you sign shows up in *The Metropolitan Chronicle* and in the city's books.

## The four stats

| Stat | What it means | What ends a run |
| :--- | :--- | :--- |
| **Public Approval** (0-100%) | Voter trust. It also multiplies monthly tax income. | `0%` at any point is an early recall. |
| **City Treasury** ($) | Pays the $8,000 monthly upkeep, plus $3,000/mo if you took the Emergency Bond. | `$0` or below is municipal default. |
| **Personal Cash** ($) | Your private account. Starts at $5,000. | Does not end a run, but $120,000 unlocks **Flee Country**. |
| **Corruption Heat** (0-100, hidden) | Federal attention. Never shown as a number. | `85` or more triggers the Federal Raid ending. |

Heat is shown indirectly: red **BREAKING!** stories appear in the newspaper at Heat `20`, `40`, `60` and `75` with tier-specific warnings (swapping the desk newspaper to a red-banner breaking edition), and the office art, newspaper masthead (`Weather: Storm Watch`), and music shift into crisis mode at Heat `60`, Approval `<= 20%`, Treasury `<= $25,000`, or Month `10`.

## The brass tax regulator

Tax policy sits right on the mahogany desk as a five-notch brass lever whose nameplate shows the preset and monthly approval shift (for example, `Tax: Standard (0% Pop)`). Hover any notch to preview your monthly net budget before clicking. Income is calculated as `Approval x multiplier`, where the multipliers are 60, 80, 100, 140 and 180 dollars per approval point.

| Notch | Monthly Approval |
| :--- | :--- |
| Very Low | +4 |
| Low | +2 |
| Standard | 0 |
| High | -3 |
| Austerity | -6 |

Low taxes cost you money and buy goodwill. Austerity does the opposite. The settlement screen shows the actual numbers before the month advances.

## The Emergency Bond

Available once, when Treasury drops under $20,000. It adds $45,000 immediately, costs 8% Approval, and adds $3,000 to every month's upkeep from then on. It is a way out of a bad month, not a strategy.

## Executive Orders Folder (`O`)

Click the manila folder on your desk (or press `O`) to open the **Executive Orders** dossier. It holds two optional moves on a shared 3-month cooldown, plus your two emergency options (accessible with keys `1`-`4` inside the folder):

- **Public Rally (`1`):** Spend `$15,000` Treasury to gain `+6%` Approval (shows `Needs > $15k Treasury` or `Cooldown (X mo)` when unavailable).
- **Backroom Deal (`2`):** Pocket `+$12,000` Personal Cash at the cost of `-3%` Approval and `+10` hidden Heat (shows `Cooldown (X mo)` while cooling down).
- **Emergency Bond (`3`)** and **Midnight Charter (`4` / Flee):** Shown with their unlock requirements (`Treasury < $20k` / `Personal >= $120k`) and active inside the folder, on the bottom desk lip, and (for flight) by clicking **Personal (Flee!)** in the top HUD once unlocked. Brief **Hot Off the Press** toasts across the upper desk (`2.0s` standard, `3.0s` urgent; click to dismiss) flash every decision headline and unlock alert.

## Timed Urgent Calls, Gated Choices & Follow-Up Callbacks

High-stakes crisis calls (**16 events**, including guaranteed core urgent calls in Months 2, 4, 6, 8, 10, and 12) ring with a crimson **URGENT** badge, an immediate watch-tick cue when picked up (plus a desk phone ring if waiting as Call 2), and a live **15-second countdown bar**. Dialogue types out at `45.0f` chars/sec with brief punctuation pauses (`0.06s` on `, ; :` and `0.12s` on `. ? !`), and clicking the memo or pressing `Space`/`Enter` skips straight to the full quote. Freezing until time runs out prints a front-page scandal (`MAYOR FREEZES ON LIVE CRISIS LINE`), costs `-5%` Approval, and adds `+3` hidden Heat. Calls triggered by an earlier decision also carry a crimson **FOLLOW-UP** badge in the memo header. Gated choices show `"Min: ..."` when you meet the requirement, or dim with a lock icon and `"Needs ..."` when locked.

## Ending Screen, Archives & 8-Ending Trophy Gallery

When a term ends, the Special Edition front page displays a faint `55% goal` reference line on the 12-month chart and a `NEW TROPHY UNLOCKED` badge the first time you earn that ending. Open **Archives** from the Main Menu or Ending Screen to switch between **Past Terms** (featuring a top career summary strip, verdict-stamped run rows, and 2-step `Confirm Clear?` protection on **Clear All History**) and **Trophies (X/8)**. Unlocked endings show a gold civic trophy you can click to re-read its front page and artwork; locked endings can be clicked to open a classified hint dossier explaining how to unlock them.

## Controls

| Screen | Input | Action |
| :--- | :--- | :--- |
| Any | `F11`, `Alt+Enter`, or HUD `Full` / `Window` | Borderless fullscreen / windowed (2x crisp text) |
| Gameplay | `M` or click `Mute` in HUD | Mute music and effects (not while typing a name) |
| Main menu | Type, `Backspace`, `Enter`, click | Name, Slot 1-3, `Enter` to Resume or Play, How to Play, Blind Mode, Archives (`Esc` cancels `Confirm New?`) |
| Office hub | Click `?`, `F1`, or `/` | Open the Mayor's Briefing guide (`Space`, `Enter`, `Esc`, or outside click to close) |
| Office hub | `P` / `C`, click phone, or click bottom call prompt | Answer the next call |
| Office hub | `Left` / `Right`, `[` / `]`, or click a notch | Slide the brass tax regulator |
| Office hub | `O`, or click the Orders folder (`1`-`4` inside) | Open the **Executive Orders** dossier (Rally, Deal, Bond, Charter) |
| Office hub | `N`, or click the newspaper | Open the Chronicle |
| Office hub | `Space` / `Enter`, or click End Month | Settle the month (click a desk toast anytime to dismiss it early) |
| Office hub | Click **Emergency Bond** / **Flee Country** | Appears on the bottom lip (and inside Orders) once unlocked; clicking **Personal (Flee!)** in HUD also opens flight |
| Settlement modal | Click inside/outside, `Space`, `Enter`, `Esc` | Start the next month |
| Call screen | Click memo / `Space` / `Enter` while typing | Skip typewriter reveal instantly |
| Call screen | Click a card, `1`-`4`, or `Up`/`Down` + `Enter` | Focus and sign that directive |
| Call screen | `H` or click the button | Toggle Blind Mode |
| Newspaper / Archives | `Left` / `Right`, `PageUp` / `PageDown`, Mouse Wheel, `Esc` | Scroll pages, close (outside click closes Newspaper and Trophy modal; **Clear All History** uses 2-step `Confirm Clear?`) |
| Ending screen | Click, `Enter`, `Space`, `Esc` | Back to the menu or the Archives |

## The eight endings

| Ending | Condition |
| :--- | :--- |
| Municipal Default | Treasury reaches `$0` or below |
| Recalled Early | Approval reaches `0%` before Month 12 ends |
| Federal Raid | Heat reaches `85` |
| Airport Escape | Click **Flee Country** with Personal `>= $120,000` and Heat `< 75` |
| Caught Fleeing | Click **Flee Country** with Personal `>= $120,000` and Heat `>= 75` |
| Honest Re-Election | Finish Month 12 with Approval `>= 55%` and Heat `< 40` |
| Corrupt Re-Election (*Crooked Mayor Keeps City Hall*) | Finish Month 12 with Approval `>= 55%` and Heat `>= 40` |
| Voted Out | Finish Month 12 with Approval `< 55%` |

When two conditions overlap, the game checks in a fixed order: bankruptcy, then early recall, then the federal case, then the player's flight, then the election.

## Survival notes

- Read the budget line before ending a month. If upkeep is bigger than tax income, you are losing money even when nothing dramatic happens.
- Corruption is quiet until it is not. A choice that looks free usually adds Heat.
- Blind Mode hides the stat previews. The story reads better, but the numbers get harder.
- Each save slot keeps its own decision log and run history, so you can compare runs later in the Archives.

---

# Modding Guide: Add Your Own Events

All story content lives in `assets/sql/seed.sql`. You can add callers, choices, flags and newspaper stories without touching C++.

## How the data is shaped

Every event is one row in `events`:

| Column | Meaning |
| :--- | :--- |
| `event_id` | `month * 100 + sequence_order`, e.g. `101` is Month 1, first call |
| `month` | 1 to 12 |
| `sequence_order` | Order inside the month, normally 1 or 2 |
| `speaker_name` | Name shown above the dialogue |
| `portrait_key` | Texture key from `assets/textures/` |
| `dialogue_text` | What the caller says |
| `required_flag` | Event only appears if this flag is set, or NULL |
| `forbidden_flag` | Event is skipped if this flag is set, or NULL |
| `is_urgent` | `1` for a 15-second timed crisis call, `0` for a standard call |

Every choice is a row in `choices`, pointing at its event:

| Column | Meaning |
| :--- | :--- |
| `choice_id` | `event_id * 10 + number`, e.g. `1011` |
| `event_id` | The event this choice belongs to |
| `choice_text` | What the player signs. Narrative only. |
| `min_popularity`, `min_reserves` | Gate: shows `Min: ...` when met, or dims with `Needs ...` below these values |
| `delta_popularity`, `delta_reserves`, `delta_personal`, `delta_heat` | Stat changes |
| `sets_flag` | Flag written after the choice, or NULL |
| `news_headline`, `news_body` | What the Chronicle prints |

## Rules the seed must follow

1. **IDs stay consistent.** `event_id = month * 100 + sequence_order`, `choice_id = event_id * 10 + choice_number`. Duplicate IDs make `SeedCheck` fail.
2. **Choice text is pure narrative.** No digits, no `$`, no `%`, no `[Requires ...]` tags. The interface builds the requirement line and the stat preview from the numeric columns.
3. **Every event needs one free choice.** At least one choice must have `min_popularity = 0`, `min_reserves = 0` and `delta_reserves >= 0`, otherwise a broke or unpopular mayor can get stuck.
4. **Flags must exist before they are used.** If an event has `required_flag` or `forbidden_flag`, some earlier month must set that flag with `sets_flag`. `SeedCheck` checks the month, not just the name.
5. **Keep the two-call rhythm.** The game asks for two events per month, so new events should slot into an existing month rather than flooding one.

## Adding an event, step by step

1. Pick an unused ID, for example Month 6, fourth call: `event_id = 606`.
2. Add the event row and its choices in `assets/sql/seed.sql`, following an existing block.

```sql
INSERT INTO events (event_id, month, sequence_order, speaker_name, portrait_key,
                    dialogue_text, required_flag, forbidden_flag, is_urgent)
VALUES (606, 6, 4, 'City Engineer', 'judge',
        'The river wall is holding, Mayor, but only just. I can start repairs tonight or wait for the spring budget.',
        NULL, NULL, 0);

INSERT INTO choices (choice_id, event_id, choice_text, min_popularity, min_reserves,
                     delta_popularity, delta_reserves, delta_personal, delta_heat,
                     sets_flag, news_headline, news_body)
VALUES
(6061, 606, 'Start the repairs tonight and pay the overtime', 0, 30000,
 6, -30000, 0, -2, 'river_wall_fixed',
 'RIVER WALL REPAIRS BEGIN BEFORE THE THAW',
 'Crews worked through the night along the east bank while the mayor toured the site at dawn.'),
(6062, 606, 'Wait for the spring budget and hope the wall holds', 0, 0,
 -4, 0, 0, 0, NULL,
 'CITY WAITS ON RIVER WALL REPAIRS',
 'Opposition councillors called the delay short-sighted as engineers warned of a narrow margin.');
```

3. If you add a follow-up event in a later month, gate it with `required_flag` (for example Month 7, `event_id = 705`):

```sql
INSERT INTO events (event_id, month, sequence_order, speaker_name, portrait_key,
                    dialogue_text, required_flag, forbidden_flag, is_urgent)
VALUES (705, 7, 4, 'City Treasurer', 'treasurer',
        'Those river wall crews saved East Dock from flooding, and shippers want to thank City Hall.',
        'river_wall_fixed', NULL, 0);
```

4. Rebuild or copy the seed, then recreate the database:

```bat
build.bat
```

or, for a quick edit:

```bat
copy assets\sql\seed.sql build\assets\sql\seed.sql
del build\mayors_office.db
```

5. Run the validator:

```bat
build\SeedCheck.exe --no-pause
```

`SeedCheck` walks every event and choice and complains about broken flags, impossible gates, missing safe choices, empty text, duplicate IDs, or rumor tiers that cannot be reached. If it passes, the data is safe to ship.

## Portraits

`portrait_key` is the file name without `.png` inside `assets/textures/` (`treasurer`, `editor`, `judge`, `mob_boss`, `developer`, and so on, across 12 portraits). Unknown keys fall back to a plain solid-color box, so a typo never crashes the game, but it will look odd.

## Balance testing

`SimBot.exe` plays 10,000 simulated terms (9,300 random runs plus 700 targeted strategy runs across 7 archetypes) against your data and prints how often each ending happens. If one ending appears over 60% of the time, the numbers are off. Run it after every meaningful data change:

```bat
build\SimBot.exe --no-pause
```

---

# Architecture

The project is split into three layers, and the rule is simple: game rules never depend on graphics, and graphics never decide rules.

## The three layers

| Layer | Files | Job |
| :--- | :--- | :--- |
| **Rules** | `include/CityState.hpp`, `src/CityState.cpp`, `include/Constants.hpp`, `include/EventModels.hpp`, `include/Endings.hpp`, `src/Endings.cpp` | Choice gating, stat maths, monthly settlement, ending checks and stories. No SFML includes. |
| **Data** | `include/DatabaseManager.hpp`, `src/DatabaseManager.cpp`, `assets/sql/` | Schema, seed import, save/load, decision log, rumors, run history. |
| **Presentation** | `src/Game.cpp`, `src/GameInput.cpp`, `src/GameRender.cpp`, `src/GameRenderOverlays.cpp`, `include/Layout.hpp`, `src/main.cpp`, `src/UIWidgets.cpp`, `src/AssetManager.cpp`, `src/AudioManager.cpp` | Window, screens, drawing, input, sound. |

`SeedCheck` and `SimBot` link the rules and data layers directly, which is why they can run 10,000 terms in a second without a window.

## What each file owns

| File | Responsibility |
| :--- | :--- |
| `main.cpp` | Sets DPI awareness, finds the executable folder, opens the window, calls `Game::run()` |
| `Game.hpp` / `Game.cpp` | Window setup (including borderless fullscreen), 60 FPS loop, `update()`, dynamic OS cursor, desk headline toasts, typewriter pacing (`45.0f` cps + punctuation pauses), Urgent call audio cues, and gameplay actions (calls, end month, endings) |
| `GameInput.cpp` | Mouse, keyboard, wheel scrolling, and backdrop dismissal routing for every screen |
| `GameRender.cpp` | Main menu, Editorial Noir HUD ribbon (with hover tooltips and `Full` / `Window` label), 4 desk props (Phone, Brass Tax Regulator with `% Pop` plate, Executive Orders folder, Newspaper), clickable desk headline toasts, Orders dossier, end-of-month ledger, Mayor's Briefing, phone call dialogue with crimson `FOLLOW-UP` badges |
| `GameRenderOverlays.cpp` | Newspaper (with tier-specific rumor warnings & Storm Watch weather), contextual ending screen + chart (with `55% goal` reference line & `NEW TROPHY UNLOCKED` badge), verdict-stamped Past Terms career ledger & clickable 8-Ending Trophy Gallery |
| `Layout.hpp` | All named 1280x720 screen rectangles and button positions |
| `CityState.hpp/.cpp` | The save state plus `meetsRequirements`, `applyChoice`, `advanceMonth`, and the three ending checks |
| `Constants.hpp` | Every tunable number in one place: stats, taxes, thresholds, typewriter/toast timings, paths, hotspots |
| `Endings.hpp/.cpp` | All 8 ending codes, titles, contextual epilogue twists (`buildContextualEpilogue`), verdict stamps, categories, and locked trophy hints |
| `EventModels.hpp` | `EventData`, `ChoiceData`, `NewsEntry`, `RunRecord`, `ScreenState`, `EndingType`, `trimText` |
| `DatabaseManager.hpp/.cpp` | SQLite connection, `prepare()` + `SqlQuery`, save slots, logs, archives, and `getUnlockedEndings()` |
| `UIWidgets.hpp/.cpp` | Shared color palette, 2x supersampled `makeCrispText()`, `drawText`/`drawWrappedText`, wrapping, fitting, currency formatting, cards (`Min: ...` vs `Needs ...`), buttons |
| `AssetManager.hpp/.cpp` | Texture and dual-font cache (Segoe UI sans-serif + 3 editorial serif fonts), plain solid-color fallback boxes |
| `AudioManager.hpp/.cpp` | Music fade transitions (fade-out -> swap -> fade-in, `0.20s` fast fade-out on urgent calls), sound effect pool, mute |

## A choice, from click to newspaper

1. `Game::handleEvents` converts the mouse position with `mapPixelToCoords`, so clicks hit the right card at any window size.
2. `beginChoiceStamp` plays `stamp_thud`, animates the red `SIGNED` stamp, and hands `ChoiceData` to `CityState::applyChoice`, which adds the deltas, clamps stats to their limits, and stores any story flag.
3. `Game` writes the decision to `decision_log` and refreshes the newspaper cache through `DatabaseManager`.
4. The save slot is updated in place (`ON CONFLICT DO UPDATE`), so closing the game right after a choice loses nothing.
5. `Game` spawns floating HUD popups, displays a clickable `DESK_TOAST` (`2.0s` / `3.0s`), and rings the phone if Call 2 awaits.
6. After every step, the game asks `CityState` whether an ending has been reached.

## Ending priority

Endings are checked in a fixed order so a single month cannot produce two results:

1. `BANKRUPTCY` if Treasury is at or below zero.
2. `VOTED_OUT_EARLY` if Approval is at zero.
3. `HOUSE_RAID` if Heat is 85 or more.
4. Flight endings only when the player clicks **Flee Country**: `AIRPORT_ESCAPE` below 75 Heat, `CAUGHT_FLEEING` at 75 or above.
5. At the end of Month 12: `HONEST_REELECTION` (55%+ and Heat below 40), `CORRUPT_REELECTION` (55%+ with Heat 40+), otherwise `VOTED_OUT_ELECTION`.

## Why some decisions were made

**No SFML in `CityState`.** The moment the rules include `<SFML/...>`, the test tools need a display. Keeping them apart is what makes the 10,000-run simulator possible, and it makes the viva explanation simpler: rules in, results out.

**`ON CONFLICT DO UPDATE` instead of `INSERT OR REPLACE`.** Replace deletes the existing row first. The save slot owns its decision log and run history with cascading deletes, so replacing the slot would silently erase the run's history. `ON CONFLICT DO UPDATE` edits the row in place and appends the log entry in the same transaction.

**RAII around SQLite (automatic resource cleanup).** RAII is a C++ pattern where an object acquires a resource on creation and frees it automatically when its destructor runs at the end of a scope. `DatabaseManager` closes the SQLite connection in `~DatabaseManager()` and uses a small `SqlQuery` wrapper to call `sqlite3_finalize()` on every prepared statement. Opening a newspaper, closing it, and opening it again therefore cannot leak statements.

**`mapPixelToCoords` and 2x crisp text.** The game renders to a fixed 1280x720 view with black bars, while the window can be resized or switched into borderless fullscreen (`sf::Style::None` at native desktop resolution). Mouse coordinates always pass through `mapPixelToCoords`, and `UIWidgets::makeCrispText` rasterizes fonts at 2x size scaled by 0.5x so text stays razor-sharp on 1080p and 1440p screens.

**Text helpers instead of raw `sf::Text`.** SFML does not wrap text, and glyph widths are not uniform. `wrapText` measures real glyphs, `fitTextToWidth` shrinks headings, and the draw helpers keep the same padding on every screen.

**Plain fallback boxes.** `AssetManager` builds a plain solid-color box if an image file is missing. A typo in a texture key never crashes the game mid-call.

## Database tables

| Table | Purpose |
| :--- | :--- |
| `events` | Callers, dialogue, gating flags, `is_urgent` |
| `choices` | Stat deltas, requirements, flags, headlines |
| `save_slots` | The current run: stats, month, tax, flags, queue |
| `decision_log` | Every choice taken, by month |
| `rumors` | Heat-tier newspaper stories |
| `past_runs` | Archive summary of finished runs (also queried with `SELECT DISTINCT ending_code` for the Trophy Gallery) |
| `run_history` | Monthly Approval and Treasury snapshots (M0..M12) for the Ending Screen chart |

Deleting a save slot cascades to its log and history. When a run ends, `Game` snapshots the news and history into memory before deleting the slot, because the ending screen still needs them.

---

# Building and Testing

## What you need

- Windows 10 or 11
- MSYS2 with the **UCRT64** toolchain (GCC, CMake, Ninja)
- Nothing else. SFML 3.1.0 is vendored as a static build in `third_party/sfml-3.1.0`, and the SQLite source is compiled into the executables.

`build.bat` puts `C:\msys64\ucrt64\bin` and `C:\msys64\usr\bin` on `PATH` itself, so it works from a normal Command Prompt or by double clicking.

## Build

```bat
build.bat
```

The script does four things:

1. Configures CMake in Release mode with Ninja: `cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release`.
2. Builds the three targets: `MayorsOffice`, `SeedCheck`, `SimBot`.
3. Copies the runtime codec DLLs (freetype, FLAC, vorbis, ogg, harfbuzz, and the MinGW runtime) next to the executables.
4. Runs `SeedCheck.exe --no-pause` and `SimBot.exe --no-pause`, and stops if either one fails.

The build uses `CMAKE_CXX_STANDARD 20` with `-Wall -Wextra` on the C++ sources only (and exports `build/compile_commands.json` so IDEs detect C++20 automatically); the embedded SQLite C source is compiled without those warnings.

## Run

```bat
run.bat
```

or start `build\MayorsOffice.exe` directly. The game expects the `assets` folder beside the executable, which CMake copies after every build.

## Tests

```bat
run_tests.bat
```

### SeedCheck

Loads `assets/sql/seed.sql` through the same code the game uses, then checks:

- event and choice IDs follow the month/sequence convention,
- every event has at least one choice that cannot soft-lock the run,
- choice text is narrative only (no digits, `$`, `%` or requirement tags),
- every required or forbidden flag is set by an earlier month,
- all four Heat rumor tiers can actually be reached,
- at least 14 timed urgent calls exist (with core urgent calls in Months 2, 4, 6, 8, 10, and 12),
- trophy gallery icons exist and `getUnlockedEndings()` returns distinct unlocked endings from `past_runs`,
- the database opens with foreign keys on and the log table is writable.

It exits non-zero on the first broken rule, which is why `build.bat` stops when it fails.

### SimBot

Plays 10,000 simulated terms (9,300 random runs and 700 targeted strategy runs across 7 archetypes), applying real choices, desk actions, and monthly maths. At the end it prints how often each of the eight endings happened, plus the highest personal balance reached. It is the balance check: if one ending dominates (over 60%), the numbers in `Constants.hpp` or the seed deltas need work.

## Continuous integration

`.github/workflows/build.yml` mirrors the local build on a Windows runner:

- installs MSYS2 UCRT64 with CMake and Ninja,
- caches or builds the static SFML 3.1.0 SDK,
- configures and builds all three executables,
- copies the runtime DLLs,
- runs `SeedCheck` and `SimBot`,
- uploads `MayorsOffice-Windows-x64.zip` as an artifact,
- on a `v*` tag, attaches that zip to the GitHub release.

The workflow never changes the C++ standard itself; it reads the project's `CMakeLists.txt`, so a standard bump applies to CI automatically.

## Common problems

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `Cannot find SFML` | The vendored folder is missing or was moved | Restore `third_party/sfml-3.1.0` |
| Window opens then closes | `assets` is not next to the exe | Run from `build\` or rebuild so CMake copies assets |
| Old events still appear | The database was created from an older seed | Delete `build\mayors_office.db`, relaunch |
| `SeedCheck` fails after a data edit | A gate, flag or choice rule is broken | Read the printed line; it names the event and the rule |
| Mouse clicks land in the wrong place | Window resized or scaled | The game recomputes the letterbox view on resize; report it with the window size if it persists |
| No music | Muted with `M`, or the audio device is missing | Press `M`; the game keeps running without audio |

## Reset a run

Saves live in `build\mayors_office.db`. Deleting that file removes all three slots and the archives, and the game recreates and reseeds it on the next launch.

---

# Frequently Asked Questions
Short answers to the questions that usually come up. Each one points at the file where the answer lives.

## 1. Why SQLite for a course project?

The story is data, not code: 48 events, 152 choices, gates, flags and newspaper text. Keeping it in SQL means the game rules stay small, the content can be edited without recompiling, and saving a run is a normal transaction. SQLite is embedded, so the executable still ships as one folder.

## 2. Why is there no SFML in `CityState`?

`CityState` is the referee: requirements, stat changes, monthly maths, endings. If it included SFML, `SeedCheck` and `SimBot` would need a display or a fake window. Separating them is what allows 10,000 simulated terms in about a second.

## 3. Where does a choice actually change the game?

`Game` reads the click, finds the `ChoiceData`, and calls `CityState::applyChoice`. That function adds the deltas, clamps Approval and Heat to 0-100, stores the flag, and queues future callers. `Game` then saves the slot, logs the decision and adds the headline to the newspaper.

## 4. How are choices locked?

`CityState::meetsRequirements` checks `min_popularity` and `min_reserves` against the current stats. `UIWidgets::ChoiceCard` shows `"Min: ..."` when requirements are met and dims locked cards with a lock icon and `"Needs ..."`, while the real gate check stays in the rules layer so a click cannot bypass it.

## 5. Why `ON CONFLICT DO UPDATE` and not `INSERT OR REPLACE`?

Replace deletes the row first. `save_slots` owns `decision_log` and `run_history` through cascading foreign keys, so replacing the slot would delete the entire log of the run being saved. `ON CONFLICT DO UPDATE` edits the slot in place and appends the log entry in one transaction.

## 6. How does saving work?

Every choice and every month calls `DatabaseManager::saveGame`. It writes the stats, month, tax index, flags and the month's caller queue. Loading a slot restores exactly those values, which is why resuming mid-month works.

## 7. How are endings decided?

Three functions with a fixed order:

- `evaluateImmediateEnding`: bankruptcy, then early recall, then the federal raid.
- `evaluateFlightEnding`: only when the player clicks **Flee Country**; below 75 Heat is an escape, at 75 or above is the tarmac.
- `evaluateElectionEnding`: at the end of Month 12, 55% or more wins, and Heat decides honest versus corrupt.

Priority matters because a single click could otherwise satisfy two conditions.

## 8. What is Corruption Heat and how is it shown?

A hidden 0-100 value that most shady choices raise. The player never sees the number, only the consequences: red **BREAKING!** stories appear at 20, 40, 60 and 75, the crisis music starts at 60 or Month 10, and 85 triggers the Federal Raid. `checkAndLogHeatRumors` in `Game.cpp` handles the newspaper side.

## 9. How does the window scale without breaking clicks or blurring text?

The world is always 1280x720. `applyLetterboxView` fits that into the real window (including native borderless fullscreen via `F11` or the HUD `Full` / `Window` button) with black bars, every mouse position goes through `window.mapPixelToCoords`, and `UIWidgets::makeCrispText` rasterizes fonts at 2x size scaled down by 0.5x so text stays sharp at 1080p and 1440p.

## 10. What do the two test tools prove?

`SeedCheck` proves the content is valid: no dead gates, no missing safe choice, no flags used before they are set, all rumor tiers reachable. `SimBot` proves the balance: 9,300 random playthroughs plus 700 targeted strategy runs (10,000 total) and a report of how often each ending happens. Both reuse the game's own rules code, so they test the real thing.

## 11. Where do I change the balance?

`include/Constants.hpp` holds starting stats, upkeep, the tax table, bond values, ending thresholds, rumor tiers and file paths. Story deltas live in `assets/sql/seed.sql`. After changing either, run `SeedCheck` and `SimBot`.

## 12. What C++20 features are used?

Only the readable ones: `std::string::starts_with` for prefix checks and `.contains(...)` on sets/maps instead of `find(...) != end()`. Standard `const std::string&` and `std::sort` stay familiar so a first-year student can explain every line.

## 13. Why `using namespace std` in the `.cpp` files only?

It removes `std::` noise from implementation files without leaking names into headers that other files include. Headers keep `std::`, which keeps them safe to include anywhere.

## 14. How is audio handled?

`AudioManager` streams one `sf::Music` track at a time and transitions between tracks using a 3-state fade (`FADING_OUT` -> swap track -> `FADING_IN` -> `STEADY`, with a faster `0.20s` fade-out on urgent calls). Sound effects run through a pool of up to 8 `sf::Sound` objects so the phone and the gavel can overlap. `M` toggles mute, except while typing a name on the menu.

## 15. What would you add next?

More events and longer arcs are the cheapest wins, since the data layer already supports flags and gates. After that: a proper settings file for volume and window size, and a small event editor on top of the same SQL schema.
