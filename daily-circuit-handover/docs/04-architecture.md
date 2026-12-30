# 04 Architecture

## 1. Recommendation

**One Flutter codebase, built three ways.** The MacBook Pro builds the iPhone and Mac apps; the Windows laptop builds the Windows app from the same repository. "A separate build on Windows" is a second build machine, not a second program.

| Option | Verdict | Why |
|---|---|---|
| **Flutter (Dart)** | **Recommended** | One codebase for iPhone, Mac and Windows, all stable targets. Speech, notifications and SQLite packages cover all three. |
| SwiftUI app + separate WinUI 3 app | Rejected | Two codebases and two sets of game logic to keep identical. Roughly double the work for one user. |
| .NET MAUI (C#) | Fallback | Covers iPhone, Mac (Catalyst) and Windows in C#. Choose it only if you want to maintain the code yourself in C#. Not researched in depth here. |
| Tauri or Electron | Rejected | Desktop-first; iPhone support is weaker than Flutter's. |
| Web app | Rejected by the owner | |

Before starting, the build session must confirm: `flutter --version` is the current stable release, and `flutter doctor -v` is clean on that machine.

## 2. Repository layout

```
daily_circuit/
  CLAUDE.md
  docs/                      this handover, kept with the code
  packages/core/             pure Dart, no Flutter imports
    lib/src/models/          Item, Attempt, Round, Review, DayPlan, Settings
    lib/src/rules/           rating.dart, planner.dart, streak.dart, review.dart, mistakes.dart (plus the simple fallbacks)
    lib/src/generators/      sums.dart, span.dart
    lib/src/content/         loader.dart, validate.dart
    test/                    unit tests for every rule
  app/                       the Flutter app
    lib/data/                drift database, repositories
    lib/platform/            speech.dart, reminders.dart (one interface, per-platform code behind it)
    lib/features/            today/, event_*/, result/, skills/, notebook/, settings/, onboarding/
    lib/ui/                  theme, motion.dart (the only source of durations and curves), shared widgets
    assets/content/          the JSON banks from content/
    assets/sounds/           original or CC0 sounds, listed in SOUNDS.md
    ios/  macos/  windows/
  tool/                      content validation and import scripts
```

**Rule:** every scoring, scheduling and selection rule lives in `packages/core` with tests. The app layer only displays and stores. This is what keeps the Mac and Windows builds behaving identically.

## 3. Packages

Pin exact versions after reading each package's page on the day. Versions in brackets are what research found, not what to pin.

| Need | Package | Notes |
|---|---|---|
| Database | `drift` (2.35.x seen) | SQLite on all three targets, bundled from 2.32.0 |
| Speech | `flutter_tts` (4.2.x seen) | iOS, macOS, Windows. Voice lists differ per platform |
| Reminders | `flutter_local_notifications` (22.x seen) | Needs Flutter 3.38.1 or newer. Windows limits in section 6 |
| Time zones | `timezone` | Required by zoned scheduling. Verify |
| File export | `file_picker` or `share_plus` | Verify platform support before choosing |
| iPhone widget | `home_widget` | Milestone 7 only |
| Motion | `flutter_animate` (4.5.2 seen) | Chains and staggering. Most motion uses Flutter's own framework |
| Sound effects | `flutter_soloud` | Low latency; spike in M0. `audioplayers` is the fallback |
| Review scheduling | `fsrs` (2.0.1 seen) | Pure Dart, lives in `packages/core`. Check licence and upkeep first |
| Authored animation | `rive` (0.14.x seen) | Optional, only with original Rive files |
| State | Builder's choice (Riverpod or plain `ChangeNotifier`) | Keep it boring; the app is small |

Add nothing else without a reason written in the pull request.

## 4. Data model

SQLite through drift. All primary keys are UUID strings so that data from two devices can be merged later by union.

| Table | Columns | Purpose |
|---|---|---|
| `attempts` | id, at_utc, day, event, item_id, correct, response, millis, level_at | One row per answered item. Append-only |
| `rounds` | id, at_utc, day, event, score_pct, label, level_before, level_after, counted | One row per finished round. `counted` = part of that day's plan |
| `reviews` | item_id, event, scheduler_state_json, due_utc, updated_utc | Review card per missed item (FSRS state, or box number in the fallback) |
| `ratings` | event, rating, answers, updated_utc | Player rating per event |
| `item_stats` | item_id, difficulty, seen, right, updated_utc | Per-item difficulty and counts |
| `mistakes` | attempt_id, tag | Classified kind of error per wrong attempt |
| `decks`, `cards` | id, deck_id, front, back, source, added_utc | The Learn track's own material |
| `confidence` | attempt_id, stated_pct | Stated confidence for calibration |
| `routes`, `loci` | id, route_id, position, label | Memory palace routes |
| `palace_lists` | id, at_utc, words_json, recalled_json, delay | Palace study lists with immediate and delayed recall |
| `texts`, `digests` | id, title, body, recall_text, key_points_json, explanations_json, at_utc | Digest sessions; never leave the device |
| `decisions` | id, made_utc, question, options_json, expected, confidence_pct, opposite_case, review_day, outcome, reviewed_utc | Decision journal |
| `programmes` | id, kind, started_day, sessions_done, baseline_json | The programme in progress and its baselines |
| `checks` | id, at_utc, family, score, refresh_hz | Transfer check and Glance threshold results |
| `carry` | event, item_id, added_utc | Items to bring back in bank-based events |
| `day_plans` | day, events_json, created_utc | The plan fixed for each day |
| `tokens` | id, day, kind (earned or used) | Rest tokens |
| `user_items` | id, bank, json, added_utc | Content added after install |
| `settings` | key, value | Anchor text, reminder time, session length, focus, voice |

`day` is an integer: days since 1970-01-01 in the device's local calendar at the moment of the event. Levels are derived by replaying `rounds`, with the latest stored in `settings` as a cache.

**Derived, never stored:** streak, longest streak, skill level, ten-week strip. Compute them from `rounds`, `day_plans` and `tokens`.

## 5. Platform services

One Dart interface each, with per-platform behaviour hidden behind it.

- **`Speech`**: `speak(word)`, `stop()`, `available`. British English voice by default. If no voice is installed, `available` is false and Dictation falls back to text hints.
- **`Reminders`**: `schedule(time, anchorText)`, `cancelAll()`, `permissionStatus`. Called on every app start and whenever settings change.
- **`Haptics`** (iPhone only): light tap on right, double on wrong. No-op elsewhere.
- **`Sounds`**: `play(cue)`, three volume states. Preloads every cue at start.

## 6. Reminders per platform

| Platform | Approach | Known limit |
|---|---|---|
| iPhone | Daily repeating local notification at the set time | Needs permission; ask during onboarding after the user sets a time |
| Mac | Same as iPhone | Needs permission |
| Windows | Older package docs say a scheduled notification fires once and does not repeat. Schedule the next 14 days individually on every app start | If the app is not opened for 14 days, reminders stop. **Verify against the current package version first**; if repeating now works, use it |

The reminder for a day is cancelled when that day is completed.

## 7. Moving progress between devices

- **Version 1:** Settings has Export (one JSON file of every table) and Import (merge by id; for `reviews` and `settings` the newer `updated_utc` wins).
- **Later:** automatic sync by writing the same export to a folder the user picks inside a cloud drive they already use, and merging on start. No server and no account. iPhone access to such a folder needs its own investigation.
- Do not add a backend service in version 1.

## 8. Content pipeline

- Banks ship as JSON assets. Schemas and authoring rules: `06-content-guide.md`.
- `tool/validate_content.dart` runs in tests and fails the build on a broken item.
- Item ids are permanent. Never reuse or renumber one; `attempts` refers to them.

## 9. Testing

| Layer | What | How |
|---|---|---|
| Core rules | Level updates, planner, streak and tokens, review boxes, generators | Dart unit tests with fixed clocks and seeded randomness |
| Content | Every bank validates | Unit test |
| Database | Migrations, export then import round trip | Drift in-memory tests |
| Screens | Each event can be completed by keyboard alone | Widget tests |
| Manual | The checklist in `05-build-plan.md` per platform | By hand on each machine |

Generators take a `Random` argument so tests can seed them. Every rule that depends on "today" takes the day as an argument; nothing in `core` reads the clock.

## 10. Risks

| Risk | Mitigation |
|---|---|
| Windows reminders are weaker than Apple's | Schedule ahead; verify current package behaviour in milestone 0 |
| No good British voice installed on Windows | Detect, tell the user how to add one in Windows settings, fall back to text hints |
| Free Apple signing expires on the iPhone | Decide on the paid membership (open decision 4) |
| The seed content runs out in about two weeks | Milestone 9 expands it; see counts in `06-content-guide.md` |
| Intel MacBook Pro | Check the chip first; Flutter is phasing out Intel macOS |
| Animation quality drifts towards plain forms | The owner sign-off gate at M2 and the budgets in `07-experience-and-motion.md` |
| A 60 Hz Windows laptop shows stutter the Mac hides | Record traces on the laptop itself in M6 |
| The rating engine misbehaves with little data | Simple fallback rules stay available behind the same interface |
