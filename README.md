# Aotearoa Virtual (Beta)

A free virtual airline companion app for **Microsoft Flight Simulator 2024**, inspired by flying in New Zealand and beyond. Book a flight, fly it, and the app files your report for you.

> **Unofficial fan project.** Not affiliated with or endorsed by Air New Zealand, Microsoft, iniBuilds, SimBrief, Discord or flightsim.to.

---

<p align="center">
  <img src="https://img.shields.io/badge/Simulator-MSFS%202024-0078D4?style=for-the-badge&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Application-222222?style=for-the-badge&logo=googlechrome&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-In%20Beta-orange?style=for-the-badge" />
</p>

---

## Features

- **Bookings:** filter routes by departure, arrival, aircraft and flight time.
- **Fleet:** ATR 72-600, Dash 8 Q300, A320neo, A321neo, 787-9 and 777-300ER.
- **Automatic flight filing:** detects taxi, take-off, cruise and landing through SimConnect, and records block time and landing rate.
- **SimBrief:** opens a pre-filled flight plan in your browser. A320 flights use the iniBuilds A320neo V2 airframe.
- **Live map:** your aircraft on OpenStreetMap, plus other pilots who choose to share.
- **Pilot career:** ranks from Cadet to Check and Training Captain, awards, tours and landing stats.
- **Community:** search for pilots, follow them and see verified ticks.
- **Liveries:** links to free repaints on flightsim.to (some need paid aircraft add-ons).
- **Discord status:** shows what you're doing while you fly.

## Requirements

- Windows 10 or 11 (64-bit)
- Microsoft Flight Simulator 2024 (needed for tracking)
- Microsoft WebView2 Runtime (usually already installed on Windows 11)
- An internet connection for maps, photos and community features

## Install

1. Download the latest zip from **Releases**.
2. Extract it to a folder.
3. Run `AotearoaVirtual.exe`.

The app isn't code-signed, so Windows SmartScreen may warn you. Only download it from this repository. If you trust it, choose **More info**, then **Run anyway**.

## Your first flight

1. Create your pilot profile.
2. Start MSFS 2024 and load into a flight at your departure airport.
3. Book a route **before you start taxiing**. Plan it in SimBrief if you like.
4. Fly, keeping the app open. Minimised is fine.
5. After landing, stop and set the parking brake or shut down the engine.

The flight files itself if you take off and land within 10 NM of the booked airports. Otherwise, you can file it by hand. Time spent paused counts towards block time.

## Privacy and safety

- There are no online accounts or passwords. Your profile, Gmail address and logbook stay on your PC in `%APPDATA%\AotearoaVirtual`.
- **Flight sharing is off by default.** If you turn it on, your first name, rank, hours, medals, position and route are sent through a public relay (`broker.emqx.io`). Anyone can see this information, and names and stats can be faked. A tick means the app's maintainer verified that ID and name.
- The app also contacts OpenStreetMap for map tiles and Wikimedia Commons for photos. Discord status is passed to the Discord app on your PC.

To remove your data, use **Profile → Delete my data**, then delete the folder above.

## Known limitations

- This is a beta, so expect bugs.
- Community features depend on a free public relay that may be slow or unavailable.
- Routes, timings and aircraft details are approximate and are not for real-world navigation.

Found a problem? Open an **Issue** and include what you did, what happened, your aircraft and a screenshot. Please don't post your email or logbook file.

## Building from source

You need Go 1.22 or newer. Copy the 64-bit `SimConnect.dll` from the MSFS SDK into the source folder, then run:

```
go test track.go track_test.go
go build -ldflags="-s -w -H windowsgui" -o AotearoaVirtual.exe .
```

## Licence and credits

The project's own code is released under the MIT licence (see `LICENSE`). Third-party components are listed in `THIRD_PARTY.txt`. `SimConnect.dll` is Microsoft's and isn't covered by the MIT licence.

Map data © OpenStreetMap contributors. Photos come from Wikimedia Commons and are credited in the app.
