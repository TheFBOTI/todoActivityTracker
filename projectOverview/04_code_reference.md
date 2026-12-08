# 04 · Code Reference — Domain Core, Audio, Backgrounds

*Reference implementations. Pure Dart domain code has ZERO Flutter imports — lint-enforced.*

## 4.1 · Horizon derivation (the crown jewel)

```dart
// lib/domain/horizon.dart — PURE DART
enum Horizon { today, week, month, later }

DateTime dateOnly(DateTime dt) => DateTime(dt.year, dt.month, dt.day);

DateTime firstDayOfNextMonth(DateTime from) =>
    DateTime(from.year, from.month + 1, 1);

bool isSameDay(DateTime a, DateTime b) =>
    a.year == b.year && a.month == b.month && a.day == b.day;

/// Carry-forward rule: an OPEN task whose due date is today OR in the past
/// resolves to [Horizon.today]. Retained and surfaced until completed —
/// it never silently falls off the edge of the calendar.
Horizon horizonFor({
  required bool isComplete,
  required bool pinnedToToday,
  required DateTime? dueDate,
  required DateTime now,
}) {
  if (isComplete) return Horizon.later;      // done → out of active views
  if (pinnedToToday) return Horizon.today;   // "doing this regardless"

  final due = dueDate;
  if (due == null) return Horizon.later;     // undated → Later (pin to pull up)

  final today = dateOnly(now);
  final dueDay = dateOnly(due);

  if (!dueDay.isAfter(today)) return Horizon.today; // due today OR overdue
  if (dueDay.isBefore(today.add(const Duration(days: 7)))) return Horizon.week;
  if (dueDay.isBefore(firstDayOfNextMonth(now))) return Horizon.month;
  return Horizon.later;
}
```

## 4.2 · Task model (carry-forward aware)

```dart
// lib/domain/task.dart
class Task {
  const Task({
    required this.id,
    required this.title,
    this.notes,
    this.dueDate,              // immutable commitment; preserved while carried
    this.pinnedToToday = false,
    this.isComplete = false,
    this.completedAt,
    this.sortOrder = 0,
    required this.createdAt,
    required this.updatedAt,
  });

  final String id;             // UUIDv7 → sorts by creation, no clock skew
  final String title;
  final String? notes;
  final DateTime? dueDate;
  final bool pinnedToToday;
  final bool isComplete;
  final DateTime? completedAt;
  final int sortOrder;
  final DateTime createdAt;
  final DateTime updatedAt;

  bool isDueToday(DateTime now) {
    final d = dueDate;
    return d != null && !isComplete && isSameDay(dateOnly(d), dateOnly(now));
  }

  /// Past its date and still open → UI labels this "carried over", gently.
  bool isCarriedOver(DateTime now) {
    final d = dueDate;
    return !isComplete && d != null && dateOnly(d).isBefore(dateOnly(now));
  }

  /// Manual carry-forward: bump the commitment to a new day.
  /// Tradeoff: original date is overwritten — add an audit table if you
  /// ever need history ("this task has been waiting since…").
  Task rescheduleTo(DateTime newDue, DateTime now) =>
      copyWith(dueDate: newDue, updatedAt: now);

  Task complete(DateTime now) =>
      copyWith(isComplete: true, completedAt: now, updatedAt: now);

  Task reopen(DateTime now) =>
      copyWith(isComplete: false, completedAt: null, updatedAt: now);

  Task copyWith({/* ... all fields ... */}) => Task(/* ... */);
}
```

## 4.3 · Today ordering (kind and stable)

```dart
int todaySort(Task a, Task b, DateTime now) {
  int rank(Task t) {
    if (t.pinnedToToday) return 0;
    if (t.isDueToday(now)) return 1;
    if (t.isCarriedOver(now)) return 2;
    return 3;
  }
  final ra = rank(a), rb = rank(b);
  if (ra != rb) return ra.compareTo(rb);
  if (ra == 2) { // carried-over: oldest first — they've waited longest
    final da = a.dueDate, db = b.dueDate;
    if (da != null && db != null) return da.compareTo(db);
  }
  return a.sortOrder.compareTo(b.sortOrder);
}
```

## 4.4 · Key tests (proving the design)

```dart
// test/domain/horizon_test.dart
void main() {
  final now = DateTime(2026, 12, 8, 9, 0); // Tuesday 8th Dec

  group('horizonFor', () {
    test('overdue task lands in Today (carry-forward), not Week', () {
      expect(
        horizonFor(isComplete: false, pinnedToToday: false,
            dueDate: DateTime(2026, 12, 1), now: now),
        Horizon.today,
      );
    });

    test('task 3 days out lands in Week', () {
      expect(
        horizonFor(isComplete: false, pinnedToToday: false,
            dueDate: DateTime(2026, 12, 11), now: now),
        Horizon.week,
      );
    });

    test('task due 20 Dec stays in Month (calendar month)', () {
      expect(
        horizonFor(isComplete: false, pinnedToToday: false,
            dueDate: DateTime(2026, 12, 20), now: now),
        Horizon.month,
      );
    });

    // The disappearing-task bug:
    test('task due 5 Jan goes to Later, NOT silently dropped', () {
      expect(
        horizonFor(isComplete: false, pinnedToToday: false,
            dueDate: DateTime(2027, 1, 5), now: now),
        Horizon.later,
      );
    });

    test('pin beats due date', () {
      expect(
        horizonFor(isComplete: false, pinnedToToday: true,
            dueDate: DateTime(2027, 6, 1), now: now),
        Horizon.today,
      );
    });

    test('completed tasks leave the active views', () {
      expect(
        horizonFor(isComplete: true, pinnedToToday: false,
            dueDate: now, now: now),
        Horizon.later,
      );
    });

    test('boundary: exactly 7 days out is Month, not Week', () {
      expect(
        horizonFor(isComplete: false, pinnedToToday: false,
            dueDate: DateTime(2026, 12, 15), now: now),
        Horizon.month, // 15 - 8 = 7 days → outside the <7 window
      );
    });
  });
}
```

## 4.5 · Audio engine interface (platform-agnostic)

```dart
// lib/audio/stem.dart
enum StemId { lofi, rain, birds }

abstract class AudioEngine {
  Future<void> init();
  Future<void> loadStem(StemId id);
  Future<void> setStemVolume(StemId id, double linear); // 0.0–1.0, dB-curved
  Future<void> setMasterVolume(double linear);
  Future<void> play(StemId id);
  Future<void> fadeOut(StemId id, {Duration ramp = const Duration(milliseconds: 800)});
  Future<void> stopAll();
  Stream<EngineState> get state; // handles Android "audio focus lost"
}

// Implementations:
//   AudioEngineAndroid  → foreground service + MediaPlayer/SoundPool
//   AudioEngineDesktop  → just_audio / audioloops
```

> **Fade in/out is not optional.** Hard-stopping a looping rain sample produces an
> audible click that makes the app feel cheap. 800ms ramps, always.

## 4.6 · Background theme registry (makes "swappable" cheap)

```dart
// lib/theme/background_theme.dart
class CozyBackground {
  const CozyBackground({
    required this.id,
    required this.displayName,
    required this.shaderAsset,   // null → looping video/sprite instead
    required this.palette,
    this.videoAsset,
    this.overlay = const [],     // e.g. [dustMotes, emberGlow]
    required this.isLowPowerSafe,
  });

  final String id;
  final String displayName;
  final String? shaderAsset;
  final String? videoAsset;
  final CozyPalette palette;
  final List<OverlayEffect> overlay;
  final bool isLowPowerSafe;
}

const kCottagecore = CozyBackground(
  id: 'cottagecore',
  displayName: 'Cottagecore Kitchen',
  shaderAsset: 'shaders/cottage.frag',
  overlay: [OverlayEffect.dustMotes, OverlayEffect.windowLight],
  isLowPowerSafe: true,
);
```

Adding background #4 later = one registry entry, not a refactor.
