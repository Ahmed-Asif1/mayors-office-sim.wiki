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
| `Game.hpp` / `Game.cpp` | Window setup (including borderless fullscreen), 60 FPS loop, `update()`, dynamic OS cursor, desk headline toasts, Urgent call audio cues, and gameplay actions (calls, end month, endings) |
| `GameInput.cpp` | Mouse, keyboard, wheel scrolling, and backdrop dismissal routing for every screen |
| `GameRender.cpp` | Main menu, Editorial Noir HUD ribbon (with hover tooltips), 4 desk props (Phone, Brass Tax Regulator with `% Pop` plate, Executive Orders folder, Newspaper), clickable desk headline toasts, Orders dossier, end-of-month ledger, Mayor's Briefing, phone call dialogue with crimson `FOLLOW-UP` badges |
| `GameRenderOverlays.cpp` | Newspaper (with tier-specific rumor warnings & Storm Watch weather), contextual ending screen + chart (with `55% goal` reference line & `NEW TROPHY UNLOCKED` badge), verdict-stamped Past Terms career ledger & clickable 8-Ending Trophy Gallery |
| `Layout.hpp` | All named 1280x720 screen rectangles and button positions |
| `CityState.hpp/.cpp` | The save state plus `meetsRequirements`, `applyChoice`, `advanceMonth`, and the three ending checks |
| `Constants.hpp` | Every tunable number in one place: stats, taxes, thresholds, paths, hotspots |
| `Endings.hpp/.cpp` | All 8 ending codes, titles, contextual epilogue twists (`buildContextualEpilogue`), verdict stamps, categories, and locked trophy hints |
| `EventModels.hpp` | `EventData`, `ChoiceData`, `NewsEntry`, `RunRecord`, `ScreenState`, `EndingType`, `trimText` |
| `DatabaseManager.hpp/.cpp` | SQLite connection, `prepare()` + `SqlQuery`, save slots, logs, archives, and `getUnlockedEndings()` |
| `UIWidgets.hpp/.cpp` | Shared color palette, 2x supersampled `makeCrispText()`, `drawText`/`drawWrappedText`, wrapping, fitting, currency formatting, cards, buttons |
| `AssetManager.hpp/.cpp` | Texture and dual-font cache (Segoe UI sans-serif + 3 editorial serif fonts), plain solid-color fallback boxes |
| `AudioManager.hpp/.cpp` | Music fade transitions (fade-out -> swap -> fade-in), sound effect pool, mute |

## A choice, from click to newspaper

1. `Game::handleEvents` converts the mouse position with `mapPixelToCoords`, so clicks hit the right card at any window size.
2. The chosen `ChoiceData` is passed to `CityState::applyChoice`, which adds the deltas, clamps stats to their limits, stores the flag and queues the next month's callers.
3. `Game` writes the decision to `decision_log` and the headline to the newspaper cache through `DatabaseManager`.
4. The save slot is updated with one statement, so closing the game right after a choice loses nothing.
5. The screen moves to the settlement or the next call, and the Chronicle now has a new front page.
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
| `events` | Callers, dialogue, gating flags |
| `choices` | Stat deltas, requirements, flags, headlines |
| `save_slots` | The current run: stats, month, tax, flags, queue |
| `decision_log` | Every choice taken, by month |
| `rumors` | Heat-tier newspaper stories |
| `past_runs` | Archive summary of finished runs (also queried with `SELECT DISTINCT ending_code` for the Trophy Gallery) |
| `run_history` | Monthly Approval and Treasury snapshots (M0..M12) for the Ending Screen chart |

Deleting a save slot cascades to its log and history. When a run ends, `Game` snapshots the news and history into memory before deleting the slot, because the ending screen still needs them.
