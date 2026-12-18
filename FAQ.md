# Frequently Asked Questions
Short answers to the questions that usually come up. Each one points at the file where the answer lives.

## 1. Why SQLite for a course project?

The story is data, not code: 46 events, 146 choices, gates, flags and newspaper text. Keeping it in SQL means the game rules stay small, the content can be edited without recompiling, and saving a run is a normal transaction. SQLite is embedded, so the executable still ships as one folder.

## 2. Why is there no SFML in `CityState`?

`CityState` is the referee: requirements, stat changes, monthly maths, endings. If it included SFML, `SeedCheck` and `SimBot` would need a display or a fake window. Separating them is what allows 10,000 simulated terms in about a second.

## 3. Where does a choice actually change the game?

`Game` reads the click, finds the `ChoiceData`, and calls `CityState::applyChoice`. That function adds the deltas, clamps Approval and Heat to 0-100, stores the flag, and queues future callers. `Game` then saves the slot, logs the decision and adds the headline to the newspaper.

## 4. How are choices locked?

`CityState::meetsRequirements` checks `min_popularity` and `min_reserves` against the current stats. `UIWidgets::ChoiceCard` draws locked cards differently, but the real check is in the rules layer, so a click cannot bypass it.

## 5. Why `ON CONFLICT DO UPDATE` and not `INSERT OR REPLACE`?

Replace deletes the row first. `save_slots` owns `decision_log` and `run_history` through cascading foreign keys, so replacing the slot would delete the entire log of the run being saved. The upsert updates the slot in place and appends the log entry in one transaction.

## 6. How does saving work?

Every choice and every month calls `DatabaseManager::saveGame`. It writes the stats, month, tax index, flags and the month's caller queue. Loading a slot restores exactly those values, which is why resuming mid-month works.

## 7. How are endings decided?

Three functions with a fixed order:

- `evaluateImmediateEnding`: bankruptcy, then early recall, then the federal raid.
- `evaluateFlightEnding`: only when the player clicks **Flee Country**; below 75 Heat is an escape, at 75 or above is the tarmac.
- `evaluateElectionEnding`: at the end of Month 12, 55% or more wins, and Heat decides honest versus corrupt.

Priority matters because a single click could otherwise satisfy two conditions.

## 8. What is Corruption Heat and how is it shown?

A hidden 0-100 value that most shady choices raise. The player never sees the number, only the consequences: red **BREAKING!** stories appear at 20, 40, 60 and 75, the crisis music starts at 60 or Month 10, and 85 triggers the Dawn Raid. `checkAndLogHeatRumors` in `Game.cpp` handles the newspaper side.

## 9. How does the window scale without breaking clicks?

The world is always 1280x720. `applyLetterboxView` fits that into the real window with black bars, and every mouse position goes through `window.mapPixelToCoords` before it is compared with a rectangle. That is why the phone and newspaper hotspots still work after resizing or going fullscreen.

## 10. What do the two test tools prove?

`SeedCheck` proves the content is valid: no dead gates, no missing safe choice, no flags used before they are set, all rumor tiers reachable. `SimBot` proves the balance: 10,000 random playthroughs and a report of how often each ending happens. Both reuse the game's own rules code, so they test the real thing.

## 11. Where do I change the balance?

`include/Constants.hpp` holds starting stats, upkeep, the tax table, bond values, ending thresholds, rumor tiers and file paths. Story deltas live in `assets/sql/seed.sql`. After changing either, run `SeedCheck` and `SimBot`.

## 12. What C++20 features are used?

Only the readable ones: `std::string::starts_with` for name and prefix checks, `contains` on containers instead of `find(...) != end()`, `std::string_view` for lightweight text helpers, and `std::ranges::sort` / `std::ranges::reverse`. The goal was code a first-year student can explain line by line.

## 13. Why `using namespace std` in the `.cpp` files only?

It removes `std::` noise from implementation files without leaking names into headers that other files include. Headers keep `std::`, which keeps them safe to include anywhere.

## 14. How is audio handled?

`AudioManager` streams one `sf::Music` track at a time and transitions between tracks using a 3-state fade (`FADING_OUT` -> swap track -> `FADING_IN` -> `STEADY`). Sound effects run through a pool of up to 8 `sf::Sound` objects so the phone and the gavel can overlap. `M` toggles mute, except while typing a name on the menu.

## 15. What would you add next?

More events and longer arcs are the cheapest wins, since the data layer already supports flags and gates. After that: a proper settings file for volume and window size, and a small event editor on top of the same SQL schema.
