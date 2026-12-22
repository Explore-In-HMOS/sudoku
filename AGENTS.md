# Sudoku

6×6 Sudoku for the smart wearable (HarmonyOS watch). The level page offers Easy, Medium and Hard; the game page generates a new puzzle with a unique solution, shows a timer, highlights row, column and 2×3 box conflicts, and opens a win overlay with the time, "Play again" and "Menu". A tap on a free cell cycles 1→6→empty; the digital crown changes the selected cell's value. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `Navigation` with a route builder; view model uses `@ObservedV2`/`@Trace` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`onDigitalCrown`, `uiObserver`), Crypto Architecture Kit (`cryptoFramework.createRandom` for shuffling), Ability Kit |
| Permissions | None declared |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/NavigationPage.ets` | Root `Navigation`, pushes `LevelPage` on appear; back on the level page terminates the app |
| `entry/src/main/ets/pages/LevelPage.ets` | Difficulty buttons, passes the level as the navigation param |
| `entry/src/main/ets/pages/GamePage.ets` | Header, board, win overlay, crown input |
| `entry/src/main/ets/viewmodel/GameViewModel.ets` | Board state, timer, tap and crown handling, win check |
| `entry/src/main/ets/utils/SudokuGenerator.ets` | Backtracking solution, cell removal while the solution stays unique |
| `entry/src/main/ets/utils/SudokuValidator.ets` | Placement check, solution counter, conflict marking, win check |
| `entry/src/main/ets/components/` | `SudokuBoard`, `SudokuCell` (`@ObjectLink` on `@Observed Cell`), `TimerDisplay` |
| `entry/src/main/ets/services/NavigationService.ets` | Singleton `NavPathStack` wrapper; page names in `Page` |

## How the puzzle works

- Removal targets 18–20 (Easy), 20–22 (Medium) or 26–28 (Hard) empty cells, but one pass over the shuffled cells stops early when no more cells can go without breaking uniqueness, so Hard may end with fewer empty cells.
- Crown: degrees accumulate until 20; a positive total decrements the value, a negative one increments it.
- `checkWin` needs every cell filled and no conflict; it does not compare with the generated solution, which is not kept.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. Signing: `signingConfigs` is empty; use automatic signing or a profile with the watch UDID.
3. Build: `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- Stop the timer (`vm.dispose()`) when leaving the game page.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
