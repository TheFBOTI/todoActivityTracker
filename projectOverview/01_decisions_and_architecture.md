# 01 · Locked Decisions & Architecture

*Cozy TODO App — locked 8 Dec 2026*

## 🔒 The locked decisions

| # | Decision | Detail |
|---|----------|--------|
| 1 | **Stack** | Flutter / Dart. One codebase, real `.exe` + `.apk`. `audioloops` for multi-stem audio, `drift` (SQLite) for storage, shaders/Rive/Lottie for the animated background. |
| 2 | **Bucket model** | Derived views. A task has **one immutable `dueDate`**; Today/Week/Month are auto-filters, plus a `pinnedToToday` flag and a `later` catch-all. |
| 3 | **Carry-forward** | An **incomplete task is never auto-removed and never auto-completed.** If its date passes it stays visible in Today, *carried forward*, until marked complete. Completion is the only exit. |
| 4 | **Audio** | Multi-stem lofi / rain / birds mixer with **background playback on both platforms** (Android foreground service + media notification, Windows tray). |
| 5 | **Background** | Animated, swappable. Ship one cottagecore theme first; a registry makes adding more cheap. |

## 🚧 Edge cases handled deliberately (never silently dropped)

- **No due date → Later**, not Today. Undated tasks can't be "overdue" so they don't auto-carry. Escape hatch: *pin to Today*.
- **Carried-over ≠ recurring.** "Until marked complete" = one sticky task. True recurrence (e.g. every Monday) is a separate future feature — do not conflate.
- **Overdue tasks leave Month/Week** and live in Today only.
- **Far-future tasks (beyond this month)** land in the `later` catch-all — they never vanish.
- **"This month" = calendar month** (until the last day of the current month), NOT rolling 30 days.

## 🧭 Architecture

```
┌─────────────────────────────────────────────┐
│  UI  (Widgets — buckets, mixer, BG)         │
├─────────────────────────────────────────────┤
│  Domain  ← PURE DART, ZERO FLUTTER IMPORTS  │
│    Task model · horizonFor · carry-forward  │
│    → 100% unit-testable, no mocks needed    │
├──────────────────┬──────────────────────────┤
│  Audio Engine    │  Persistence             │
│  Stem / Mixer    │  drift (SQLite)          │
│  interface       │  settings repo           │
│  ┌────────────┐  │  JSON export/import      │
│  │ Android FGS│  │                          │
│  │ Win tray   │  │                          │
│  └────────────┘  │                          │
└──────────────────┴──────────────────────────┘
```

**Non-negotiable rule:** bucket + carry-forward logic lives in pure Dart with no Flutter imports.
That's the whole risk surface, and it becomes boring unit tests instead of widget-test archaeology.
Enforced by a custom lint rule (see `05_tooling_and_setup`), not by willpower.

## 📦 Planned project structure

```
lib/
├── domain/          # PURE DART — no flutter/material imports (lint-enforced)
│   ├── horizon.dart
│   └── task.dart
├── audio/
│   ├── stem.dart            # interface
│   ├── engine_android.dart  # foreground service impl
│   └── engine_desktop.dart  # just_audio / audioloops impl
├── data/
│   ├── db.dart              # drift database
│   └── task_repository.dart
├── theme/
│   ├── background_theme.dart
│   └── backgrounds/
│       └── cottagecore.dart
├── shaders/
│   └── cottage.frag
└── ui/
    ├── home/
    ├── mixer/
    └── settings/
```
