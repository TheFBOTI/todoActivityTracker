# 🌿 Cozy TODO App — Notes Bundle

*A cosy cottagecore TODO app for Windows 11 & Android. Planned 8 Dec 2026.*

## 📂 What's in this set

| File | What it is |
|------|-----------|
| `00_README_start-here` | This index |
| `01_decisions_and_architecture` | The locked decisions (stack, bucket model, carry-forward, audio) + architecture diagram |
| `02_build_plan_and_milestones` | The 8 milestones (M0–M7), ~30 working days, with "ship it when" gates |
| `03_jira_board_gherkin` | All 34 tickets across 8 epics, Given/When/Then format |
| `04_code_reference` | Domain core (horizon + task + sorting), audio engine interface, background registry |
| `05_tooling_and_setup` | IntelliJ Ultimate setup, Flutter SDK, Windows/Android build requirements, keystore, shader harness |
| `06_risks_and_open_questions` | Risk register + things still deliberately undecided |

## 🗺️ Reading order

1. **`01`** — understand the design
2. **`02`** — understand the order we build in
3. **`05`** — set up the machine (IntelliJ Ultimate)
4. **`03` + `04`** — when you actually start coding M1

## 🔑 The three locked decisions (tl;dr)

1. **Stack:** Flutter/Dart — one codebase → `.exe` + `.apk`, fully offline
2. **Buckets:** derived views. One immutable `dueDate`, Today/Week/Month are filters, plus `pinnedToToday` and a `later` catch-all
3. **Carry-forward:** an incomplete task is NEVER auto-removed or auto-completed — it stays in Today, carried forward, until marked complete. Completion is the only exit.
