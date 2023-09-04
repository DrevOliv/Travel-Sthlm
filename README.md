<p align="center">
  <img src="Auto%20Resa/Assets.xcassets/AppIcon.appiconset/1024.png" alt="Auto Resa app icon" width="128" height="128">
</p>

<h1 align="center">Auto Resa</h1>

<p align="center">
  <b>Getting around Stockholm by metro, bus, commuter train and tram.</b><br>
  Open the app and see your next ride home, without typing anything.
</p>

<p align="center">
  <a href="https://apps.apple.com/se/app/auto-resa/id1629740561">
    <img src="https://img.shields.io/badge/App_Store-Download-0D96F6?logo=apple&logoColor=white" alt="Download on the App Store">
  </a>
  <img src="https://img.shields.io/badge/iOS-15.5%2B-lightgrey?logo=apple" alt="iOS 15.5+">
  <img src="https://img.shields.io/badge/Swift-SwiftUI-F05138?logo=swift&logoColor=white" alt="Swift and SwiftUI">
</p>

---

## About

Auto Resa is an iPhone app for SL, Stockholm's public transport. You save the trips you take often, like *T-Centralen → Nacka station*. When you open the app, it uses your location to find the saved trip that starts near you and lists the next departures in real time.

You can also browse live departures from any station, find stations near you on a map and get a notification shortly before your bus or train leaves.

The app is in Swedish.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/trips.jpg" width="160" alt="Planned trips"></td>
    <td align="center"><img src="docs/screenshots/departures.jpg" width="160" alt="Departures from a station"></td>
    <td align="center"><img src="docs/screenshots/reminder.jpg" width="160" alt="Departure reminder"></td>
    <td align="center"><img src="docs/screenshots/search.jpg" width="160" alt="Search for a station"></td>
    <td align="center"><img src="docs/screenshots/map.jpg" width="160" alt="Stations near you on a map"></td>
  </tr>
  <tr>
    <td align="center"><sub>Your saved trips</sub></td>
    <td align="center"><sub>Live departures</sub></td>
    <td align="center"><sub>Departure reminders</sub></td>
    <td align="center"><sub>Station search</sub></td>
    <td align="center"><sub>Stations near you</sub></td>
  </tr>
</table>

## Features

- **Saved trips (Planerad Resa):** Save start and destination pairs. The app matches your location against them and shows upcoming journeys for the trip that starts nearby. Each journey lists its lines and types of transport. Pull down to refresh.
- **Real-time times:** Times come from SL in real time. When a departure is late or early, the scheduled time is shown struck through next to the new one.
- **Live departures (Stationer):** See the stations around you and the next departures from each, grouped by type of transport (Tunnelbana, Pendeltåg, Tvärbana and so on). Lines are color-coded.
- **Station search:** Find a station by name, or choose one from a map of the stations near you.
- **Departure reminders:** Swipe a departure to get a notification a set number of minutes before it leaves.
- **Settings:**
  - Reminder lead time: 1 to 60 minutes (default 15).
  - Search radius for nearby stations: up to 2,000 m (default 1,000 m). Fine-tune mode changes it in 50 m steps.

## Built with

- **Swift and SwiftUI** for the interface
- **Core Data** to store saved trips
- **Core Location** and **MapKit** for nearby stations and the map
- **UserNotifications** for departure reminders
- **SL open APIs** (via Trafiklab) for nearby stops, station search, real-time departures and journey planning

## Getting started

Requirements: a Mac with Xcode, and iOS 15.5 or later on the simulator or device.

```bash
git clone <repo-url>
cd Travel-Sthlm
open AutoResa.xcodeproj
```

Choose the **AutoResaMedIN** scheme and press **Run**. The app asks for:

- **Location**, to find stations and saved trips near you
- **Notifications**, to send departure reminders

On the simulator, set a Stockholm location under **Features → Location** so there are nearby stations.

## Project structure

```text
Auto Resa/
├── Main/                 App entry point and root views
├── Api/                  SL API calls and response models
├── Bestämd resa/         Saved trips: list, create, search and Core Data
├── resor vid location/   Nearby stations and live departures
├── Notification/         Departure reminders
├── Loactions/            Location permission and updates
├── Settings/             Reminder time and search radius
└── Assets.xcassets/      App icon and colors
```

## Author

Made by **Oliver Drevet**.
