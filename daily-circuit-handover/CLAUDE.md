# CLAUDE.md

Guidance for Claude Code working in this repository.

## Project

Daily Circuit: a personal, offline, single-user daily trainer for spelling, vocabulary, written usage, mental arithmetic and working memory. One Flutter codebase built for iPhone and Mac (on the MacBook Pro) and for Windows (on the Windows laptop).

Read `docs/` in numeric order before changing anything. `docs/02-product-spec.md` and `docs/03-game-specs.md` are the source of truth for behaviour, `docs/07-experience-and-motion.md` for how it looks, moves and sounds, `docs/08-advanced-engine.md` for difficulty, review scheduling and planning, `docs/09-raising-intelligence.md` for what the app may claim and the features built on that evidence, and `docs/10-ability-training.md` for the programmes.

## Hard rules

1. **Original work only.** Follow the approach of daily brain-training apps; never copy a specific app's games, names, wording, artwork, sounds or content. Do not use the name Elevate anywhere in the product.
2. **Rules live in `packages/core`.** Scoring, levels, item selection, the day planner, streak, tokens and review scheduling are pure Dart with unit tests. No Flutter imports there, no reading the clock, no unseeded randomness.
3. **No behaviour change without a test.** If a rule in `docs/03-game-specs.md` must change, change the document in the same commit.
4. **Offline first.** No network calls in version 1. No analytics, no accounts, no backend.
5. **Content ids are permanent.** Never renumber or reuse one.
5a. **The owner's texts, journal entries and decks are private.** They stay in the local database, are never logged, and never leave the device except through the owner's own export.
6. **No invented facts.** If a package's behaviour on a platform is unknown, write a spike and record the result here before depending on it.
7. **Ask before adding a dependency** beyond those in `docs/04-architecture.md` section 3.
8. **Motion comes from tokens.** Durations, curves and springs are defined once in `app/lib/ui/motion.dart`. No literal durations in feature code.
9. **Reduced motion is a first-class mode.** Every animation has a cross-fade equivalent, and no information depends on an animation having played.
10. **Performance budgets are acceptance criteria** (`docs/07-experience-and-motion.md` section 9). Measure in profile mode on real devices and record the numbers.
11. **Honest claims only.** Nothing in the app may claim more than `docs/09-raising-intelligence.md` and `docs/10-ability-training.md` support. Where a session is shorter than the research dose, the app says so. No promise of a higher IQ. Experimental features are labelled as such.
12. **Owner sign-off gates.** Do not build events two to six before the owner approves the Dictation slice (M2).

## Commands

```
flutter pub get
flutter test                               # all tests, core and app
dart test packages/core                    # rules only, fast
dart run tool/validate_content.dart        # content banks
flutter run -d macos                       # Mac
flutter run -d ios                         # iOS simulator (Mac only)
flutter run -d windows                     # Windows
flutter build macos | ios | windows --release
```

Adjust if the layout differs once M0 is done, and keep this section current.

## Style

- Dart with the standard `flutter_lints` set; `dart format` before every commit.
- Small files, one feature folder per screen.
- User-facing text: British English, sentence case, plain words. Right and wrong states always carry a word or icon as well as a colour.
- Every interactive control reachable and operable by keyboard on desktop.

## Machines

- **Mac** owns `main`, `ios/` and `macos/`.
- **Windows** works on the `windows` branch, owns `windows/`, and opens pull requests. It must not change `packages/core` behaviour without a test and a note in the pull request.
- Run `flutter doctor -v` at the start of a session on a machine not used recently.

## Current state

Update this section at the end of every milestone.

- Flutter version: _not recorded yet_
- Pinned packages: _not recorded yet_
- Milestone reached: none (handover received)
- Spike results (speech, notifications, sound latency, frame times per platform): _not run yet_
- Owner sign-off on the Dictation slice: _not given yet_
- Open decisions answered by the owner: _none yet; defaults in `docs/02-product-spec.md` section 11 apply_
