# How To Build App Lifecycle Hub

Smart wearable (HarmonyOS watch) codelab: a one-page "Lifecycle Hub" dashboard for app-level Ability Kit APIs. On start it reads `ApplicationContext` (app name, process name, cache dir), subscribes to an `EventHub` channel, registers an `EnvironmentCallback` for configuration and memory-level changes, and scans `getRunningProcessInformation()` every 6 seconds. Two tabs show the event flow (Events) and the process table (Process); the bottom buttons emit an EventHub signal, step a simulated memory level (Moderate, Low, Critical) and rescan processes. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Target HarmonyOS 6.0.0(20), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | Ability Kit (`common.ApplicationContext`, `common.EventHub`, `EnvironmentCallback`, `appManager.ProcessInformation`, `AbilityConstant.MemoryLevel`), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET` (declared; the app makes no network calls) |
| Tested on | Huawei Watch 5, wearable emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Everything: `HubEnvironmentCallback`, event log and process row models, bootstrap, tabs, bottom actions |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Template ability, loads `pages/Index` |

## How the hub works

- `bootstrap()` runs in `aboutToAppear`: context, EventHub, environment callback, first process scan, a "Dashboard mounted" signal, then the 6-second ticker.
- `aboutToDisappear` must undo all three: `eventHub.off`, `applicationContext.off('environment', id)` and `clearInterval`. Keep that symmetric when adding listeners.
- The Memory button calls `applyMemoryLevel(..., 'Manual')`; real levels arrive through `onMemoryLevel` only when the system reports pressure.
- A sandboxed app only sees its own processes in `getRunningProcessInformation()`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
