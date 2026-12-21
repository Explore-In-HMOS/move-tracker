# Move Tracker App

HarmonyOS smart watch activity tracker: Start Tracking runs a location continuous task and records GPS points, distance (haversine, steps under 2 m ignored) and average speed; Stop saves the session. History lists sessions in an `ArcList`; Dashboard is an ArkWeb page from `rawfile/` that draws each route as an SVG polyline (green start, red end) and can delete a session through a JavaScript bridge. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a router map; HTML/CSS/JS dashboard |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`); model version 5.1.0 |
| Kits | Location Kit (`geoLocationManager.on('locationChange')`), Background Tasks Kit (`BackgroundMode.LOCATION`), ArkWeb (`@ohos.web.webview`), Notification Kit, Ability Kit (`wantAgent`, `abilityAccessCtrl`), `@ohos.arkui.ArcList` |
| Permissions | `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION`, `ohos.permission.KEEP_BACKGROUND_RUNNING`, `ohos.permission.PUBLISH_AGENT_REMINDER` (not used by the code) |
| Background mode | `location` on `EntryAbility` |
| Tested on | Huawei Watch 5 (README) |
| Bundle name | `com.hmosdemos.wearable.move_tracker_app` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Requests location permissions and notification enable, builds the continuous task `WantAgent` (`WantAgentObj` in `AppStorage`) |
| `entry/src/main/ets/pages/MainPage.ets` | Start/Stop button, History and Dashboard buttons; hosts `Navigation` (`@Provide('pathStack')`) |
| `entry/src/main/ets/pages/HistoryPage.ets` | `ArcList` of sessions: distance, average km/h, point count, start/end time |
| `entry/src/main/ets/pages/DashboardPage.ets` | `Web` on `dashboard.html`; sends records with `runJavaScript('updateRuns(...)')`, exposes `jsBridge.deleteActivity` |
| `entry/src/main/ets/services/BackgroundTaskService.ets` | `startBackgroundRunning(LOCATION)` then `startTracking`, and the reverse |
| `entry/src/main/ets/services/LocationService.ets` | Location subscription (`NAVIGATION` scenario), haversine distance, average speed on stop |
| `entry/src/main/ets/data/ActivityStore.ets` | In-memory list of `ActivityRecord`; sessions are lost when the app process ends |
| `entry/src/main/resources/rawfile/` | `dashboard.html`, `script.js` (route drawing, delete button), `style.css` |
| `entry/src/main/resources/base/profile/route_map.json` | `dashboardPage`, `historyPage` |

## Before it runs

- Grant location when asked at first launch; tracking needs a GPS fix, so test outdoors or with a mocked location on the emulator.
- The `WantAgent` in `EntryAbility.ets` targets bundle `com.hmosdemos.movetrackerapp`, which is not the app's bundle name; align it if the continuous task notification must reopen the app.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Unsubscribe location (`geoLocationManager.off`) and stop the continuous task together.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
