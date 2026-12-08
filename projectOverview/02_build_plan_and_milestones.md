# 02 · Build Plan & Milestones

*~30 working days. A shippable cosy thing at every milestone — no big bang.*

| # | Milestone | Ship it when… | Est. |
|---|-----------|---------------|------|
| **M0** | Skeleton + design tokens | Both platforms build & run (`flutter build windows` / `apk --release`). Empty cosy shell. Shader preview harness exists. | 2–3 d |
| **M1** | **Domain core** (pure Dart + tests) | `horizonFor` + carry-forward logic passes 30+ unit tests (midnight rollover, month boundaries, leap years, vanish-proofing). No UI. | 3–4 d |
| **M2** | Three-bucket UI + CRUD | Create/complete/reorder works. Midnight rollover + carry-forward correct. Undo completion (B12). | 5–7 d |
| **M3** | **Audio engine** | One stem loops seamlessly (no click at loop boundary), then 3-stem mixer with per-stem + master volume. Android background playback via foreground service. | 4–6 d |
| **M4** | **Animated background** | One cottagecore shader, swappable via registry, pausable, respects battery saver. | 4–6 d |
| **M5** | Persistence + backup | drift/SQLite wired up, settings survive restart, JSON export/import verified. | 3 d |
| **M6** | Nudges + platform shell | Windows tray (show/pause/quit), Android notifications, morning nudge, evening carry-over summary. | 4–5 d |
| **M7** | Background library | 3+ swappable themes, low-power mode, theme picker persisted. | 3–4 d |

## 🔑 Sequencing rules

- **M1 before M2 on purpose.** Never build a UI on logic you haven't proven.
- **M1–M2 alone is already a shippable TODO app** — everything after that is cosy polish.
- **M3 is the real scope of this project**, not the TODO list. Three simultaneous
  seamlessly-looping stems with Android background playback is a foreground
  service and a mixer. It gets its own milestone.
- **M4's shader harness is built in M0**, so you iterate on the shader without
  booting the whole app.

## 🧪 Definition of done (per milestone)

- `flutter analyze` clean
- `flutter test` green
- Custom lint (no flutter imports in `lib/domain/`) passing
- Both `flutter build windows --release` and `flutter build apk --release` exit 0
- The milestone's tickets (from `03_jira_board_gherkin`) demonstrably satisfied
