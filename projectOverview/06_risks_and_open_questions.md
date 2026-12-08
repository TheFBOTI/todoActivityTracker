# 06 · Risks & Open Questions

## ⚠️ Risk register

| Risk | Impact | Mitigation | Tickets |
|------|--------|-----------|---------|
| Audio asset licensing | Ship-blocker | CC0 only, or synthesise rain/white noise procedurally (filtered noise = zero bytes, infinite variation). Birds need real assets. Track attribution in a manifest. | D6, D7 |
| APK size from audio | Bloat | 96kbps Ogg/Opus, 90s seamless loops, ≤12 MB budget. | D7 |
| Android kills background audio | Core feature broken | Foreground service + media notification. Plus OEM battery-whitelist instructions. | D4, H2 |
| Unsigned `.exe` → SmartScreen | Trust | Code-sign, or document "More info → Run". | — |
| Animated background drains battery | Uninstalls | `isLowPowerSafe` flag + respect battery saver. | C3, E1 |
| "This month" ambiguity | Wrong behaviour | Pinned to *calendar month* (not rolling 30 days). Decided. | B2 |
| Shader behaviour differs Windows vs Android | M4 surprise | 30-min spike in M0. | E1 |
| Scope: three apps in one | Never ships | Milestone sequencing. M1–M2 alone is shippable. | — |
| Today list grows forever via carry-forward | UX rot | Future: sweep/defer affordance. Not v1. | B8, G2 |

## ❓ Open questions (deliberately undecided — don't forget them)

1. **Audio sourcing:** CC0 assets vs procedural synthesis vs commissioned?
   Recommendation: procedural rain/white noise + CC0 birds. *This is the one
   that could actually block shipping — decide before M3.*
2. **`rescheduleTo` overwrites the original due date.** Fine for v1. If you ever
   want "this task has been waiting since…" history, add an audit table.
3. **Release signing distribution:** personal use (sideload + self-trust) vs
   Play Store (AAB + Play signing + one-off £21/$25 fee)?
4. **Windows distribution:** portable Release folder vs MSIX installer?
   Portable is simplest; MSIX gives you updates.

## 🔮 Future (explicitly NOT in v1)

- True **recurring tasks** (every Monday etc.) — deliberately separate from carry-forward.
- **Sweep/defer** affordance for an ever-growing Today list.
- **Gentle streaks / stats** — cosy, never shaming.
- **Widget / lock-screen** quick-add.
- Optional **sync** (would unlock Ultimate's HTTP Client + a backend).

## 🗓️ Decisions log

| Date | Decision |
|------|----------|
| 8 Dec 2026 | Stack: Flutter/Dart (Tauri 2 was the challenger) |
| 8 Dec 2026 | Bucket model: derived views + pin flag + Later catch-all |
| 8 Dec 2026 | Carry-forward: completion is the only exit (user-clarified) |
| 8 Dec 2026 | Background audio: yes on both platforms (FGS + tray) |
| 8 Dec 2026 | IDE: IntelliJ IDEA Ultimate (not Android Studio; hybrid SDK-manager escape hatch) |
