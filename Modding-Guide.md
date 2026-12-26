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
| `min_popularity`, `min_reserves` | Gate: the choice is greyed out below these values |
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
