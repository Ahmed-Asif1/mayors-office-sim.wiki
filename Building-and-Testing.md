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
