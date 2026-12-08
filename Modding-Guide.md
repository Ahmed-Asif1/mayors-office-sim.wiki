# Modding Guide: Add Your Own Event (No C++ Needed)

All 43 events and 137 choices live in ssets/sql/seed.sql. You can add new callers or choices without recompiling C++.

## Rules
1. **Event ID:** month * 100 + sequence_order (e.g., 104 for a Month 1 event).
2. **Choice IDs:** event_id * 10 + 1..4 (3 or 4 choices per event).
3. **Pure Narrative Text:** Keep choice_text free of $, %, or numbers — the game renders stat previews automatically from the numeric columns.
4. **Soft-Lock Safety:** At least one choice per event must have min_popularity = 0, min_reserves = 0, and delta_reserves >= 0.

## Steps
1. Add your INSERT INTO events and INSERT INTO choices rows in ssets/sql/seed.sql.
2. Copy ssets/sql/seed.sql into uild/assets/sql/seed.sql (or run uild.bat).
3. Delete uild/mayors_office.db so the game recreates the database on next launch.
4. Run SeedCheck.exe to verify your new event passes every integrity rule.
