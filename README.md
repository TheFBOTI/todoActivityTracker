# 🌿 Cozy TODO App

A warm, cottagecore TODO and activity tracker for Windows 11 and Android. It works fully offline, and it comes with a lofi/rain/birds ambience mixer and a living animated background.

## ✨ What we're building

A calm place to keep your tasks. Not another productivity battlefield, just a cosy corner where your to-dos never disappear, never guilt you, and always wait for you by the fire.

Here's what that means in practice:

- 🗓️ **One list, three gentle horizons.** Every task has a single due date, and *Today*, *This Week* and *This Month* are just different views onto it. There's also a `Later` catch-all, so nothing ever vanishes.
- 🕯️ **Carried forward, never gone.** An incomplete task is never auto-removed and never auto-completed. If its day passes, it stays in Today and quietly waits until you mark it done. Completing it is the only way out.
- 🎧 **A built-in ambience mixer.** Blend lofi, rain and birdsong in multiple stems with seamless looping. It keeps playing in the background on both platforms, using a foreground service and media notification on Android, and a tray icon on Windows.
- 🍄 **A living background.** An animated, swappable scenery (cottagecore to start) that sets the mood. You can pause it, and it's friendly to your battery.
- 📴 **Fully offline.** No accounts, no cloud, no tracking. Your tasks are yours.

## 🏗️ How it's built

We're using Flutter and Dart, so one codebase ships a native `.exe` and an `.apk`. The bits we're least sure about, like bucket and carry-forward logic, live in a pure Dart domain core with zero Flutter imports. A custom lint rule enforces that, which turns the riskiest part of the app into fast, boring unit tests. Storage runs on drift (SQLite) with JSON export and import, audio uses audioloops for the stem mixer, and the background is built with shaders/Rive/Lottie.

```
UI (buckets, mixer, background)
 └── Domain (pure Dart: task model, horizons, carry-forward)
      ├── Audio engine (stem mixer, background playback)
      └── Persistence (drift/SQLite, settings, export/import)
```

## 🚀 The plan

We'll ship in 8 milestones and every milestone ends with something you can actually use:

| Milestone | Delivers |
|-----------|----------|
| M0 | Skeleton and design tokens, plus a shader preview harness |
| M1 | **Domain core:** horizon and carry-forward logic, fully unit-tested |
| M2 | Three-bucket UI and task CRUD with midnight rollover |
| M3 | **Audio engine:** seamless multi-stem mixer with background playback |
| M4 | Animated cottagecore background (swappable and pausable) |
| M5 | Persistence and JSON backup/restore |
| M6 | Nudges, Windows tray and Android notifications |
| M7 | Background theme library and low-power mode |

M1 and M2 together are already a shippable TODO app. Everything after that is cosy polish.

## 📚 Project docs

The detailed planning lives in [`projectOverview/`](projectOverview/):

- `01_decisions_and_architecture.md` covers the locked design decisions and architecture
- `02_build_plan_and_milestones.md` has the milestones and sequencing
- `04_code_reference.md` is the domain core and audio engine reference
- `05_tooling_and_setup.md` walks through IntelliJ and Flutter setup for Windows and Android
- `06_risks_and_open_questions.md` lists the risks and the things we've deliberately left open