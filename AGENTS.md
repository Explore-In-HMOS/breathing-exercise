# Breathing Exercises

Smart watch breathing coach. The session page animates a circle through the phases of the chosen technique (4-7-8, Box, Wim Hof style or a custom inhale/hold/exhale rhythm), counts down each phase, vibrates on phase changes and ends after the configured session length with a summary. A stats page shows the day streak and total minutes. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder in `Index.ets` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (incl. `ArcButton`), Sensor Service Kit through `@ohos.vibrator`, Ability Kit, Core File Kit (backup extension), Performance Analysis Kit |
| Permissions | None declared (`module.json5` has no `requestPermissions`) |
| Third-party packages | `@ohos/lottie` ^2.0.23 in `oh-package.json5`, not imported by the code; a root `package.json` lists npm `lottie` and is not used by the build |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Menu (Start, Techniques, Statistics, Settings); owns the `NavPathStack` (`@Provide('pageStack')`) and the page map |
| `entry/src/main/ets/pages/Main.ets` | Session: phase timer and circle size intervals, vibration, session timeout, saves the result |
| `entry/src/main/ets/pages/TechniquesPage.ets` | Pick a preset or the custom rhythm (`selectedTechniqueId`) |
| `entry/src/main/ets/pages/Settings.ets` | Session length (1 to 30 min), custom inhale/hold/exhale seconds, daily reminder toggle |
| `entry/src/main/ets/pages/SummaryPage.ets`, `StatsPage.ets` | Session result; streak and total minutes |
| `entry/src/main/ets/model/BreathingTechnique.ets` | `PRESET_TECHNIQUES` with phases and durations; `custom` is filled at runtime |
| `entry/src/main/ets/service/StatsService.ets` | Appends sessions, adds minutes, updates the consecutive-day streak |
| `entry/src/main/ets/modifier/TextModifier.ets` | Shared text `AttributeModifier` for the menu |
| `entry/src/main/ets/animation/Breath.json` | Lottie animation file, not referenced by the code |
| `entry/src/ohosTest/ets/test/BreathingLogic.test.ets` | Instrumented tests for the preset techniques |

## State and storage

- All settings and stats are `AppStorage` keys persisted with `PersistentStorage.persistProp` in `EntryAbility` (`time`, `speed`, `selectedTechniqueId`, `customInhale`, `customHold`, `customExhale`, `streak`, `totalMinutes`, `sessions` as a JSON string, `lastExerciseDate`, `dailyReminder`). Pages bind them with `@StorageLink`; add a `persistProp` call for every new key.
- `speed` divides phase timing in `Main.ets` but has no control in Settings, so it stays 1.
- `dailyReminder` only stores the toggle; no reminder is scheduled.
- `Main.ets` clears its intervals and timeout in `aboutToDisappear`; keep that when changing the timers.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator; vibration needs a real device. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
