> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/move-tracker/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# Move Tracker App

MoveTracker is an activity tracking application.It records walking, running or cycling sessions, draws the route and shows summary statistics.
# Preview

<div>
  <img src="screenshots/1.png" width="25%">
  <img src="screenshots/2.png" width="25%">
  <img src="screenshots/3.png" width="25%">
</div>

# Use Cases

- Real-time location tracking
- Background task for continuous tracking when the app is minimized
- Route drawing (start = green, end = red, path = blue)
- Activity statistics: distance, average speed, points count
- History of past activities
- Dashboard with ArkWeb

# Tech Stack

- **Languages**: ArkTS, ArkUI
- **Frameworks**: HarmonyOS 6.0.0 Beta3
- **Tools**: DevEco Studio 6.0.0.828
- **Libraries**:
    - `@kit.ArkUI`
    - `@kit.AbilityKit`
    - `@kit.BasicServicesKit`
    - `@kit.PerformanceAnalysisKit`
    - `@kit.NotificationKit`
    - `@kit.LocationKit`
    - `@ohos.web.webview`
    - `@ohos.resourceschedule.backgroundTaskManager`

# Directory Structure

```
entry/
├── src/main/
│ ├── resources/rawfile/
│ │ ├── style.css
│ │ └── script.js
│ │ └── dashboard.html
├── src/main/ets/
│ ├── services/
│ │ ├── LocationService.ets
│ │ └── BackgroundTaskService.ets
│ │
│ ├── entryability/
│ │ └── EntryAbility.ets
│ │
│ ├── entrybackupability/
│ │ └── EntryBackupAbility.ets
│ │
│ ├── data/
│ │ ├── ActivityStore.ets
│ │
│ ├── pages/
│ │ ├── DashboardPage.ets
│ │ ├── HistoryPage.ets
│ │ ├── MainPage.ets
│ │
```

# Constraints and Restrictions
## Supported Device

* Huawei Watch 5

# License

**MoveTracker** is distributed under the terms of the MIT License

See the [LICENSE](./LICENSE) for more information.
