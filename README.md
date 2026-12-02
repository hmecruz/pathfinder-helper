# Pathfinder Helper

An Android companion app prototype for players of the Pathfinder tabletop role-playing game.

![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF?logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-API%2028%2B-34A853?logo=android&logoColor=white)
![Material](https://img.shields.io/badge/Material%20Components-757575?logo=materialdesign&logoColor=white)

## About

The app organises a player's lore, spells, items, characters and campaigns in one place. It is a user-interface
prototype, built in Kotlin in 2024: the screens and navigation are in place, and the data is sample data.

## Features

- A bottom bar that switches between Lore, Spells, Items, Character and Campaign.
- Searchable lists of characters and campaigns.
- Creation dialogs for new characters and campaigns, as mock-ups.
- A side drawer with placeholder entries for profile, settings and sharing.

## Status

- The lists hold fixed sample entries, and nothing is saved.
- Lore, Spells and Items show category buttons that don't do anything yet.

## Built with

| | |
|---|---|
| Language | Kotlin 1.9 |
| Build | Android Gradle Plugin 8.3 |
| Android | minimum API 28 (Android 9), target API 34 |
| UI | Material Components, view binding, one activity with fragments |

## Getting started

Open the `APP/` folder in Android Studio and run it on an emulator or a device. Or build from the command line:

```bash
cd APP
sh gradlew assembleDebug
```
