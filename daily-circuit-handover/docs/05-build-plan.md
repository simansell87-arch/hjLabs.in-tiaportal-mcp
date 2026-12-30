# 05 Build plan

Two machines, one repository. The Mac leads; Windows follows from the same commits.

## Before you start

**Owner**

- Answer the open decisions in `02-product-spec.md` section 11, or accept the defaults.
- Fill in `owner-notes.md` (five short questions on how the app should feel).

**MacBook Pro**

- Check the chip (Apple menu, About This Mac). Apple silicon is expected; if it is Intel, read the Intel note in `04-architecture.md` section 10 first.
- Install Xcode from the App Store and open it once to accept the licence.
- Install Flutter (stable channel) following https://docs.flutter.dev/get-started for macOS, with the iOS and macOS targets.
- Run `flutter doctor -v` and fix everything it reports for iOS and macOS.
- Have an Apple ID signed in to Xcode for signing.

**Windows laptop**

- Windows 10 or 11, x64 or Arm64.
- Install Git, then Visual Studio with the "Desktop development with C++" workload. Allow about 26 GB.
- Install Flutter (stable channel) following https://docs.flutter.dev/platform-integration/windows/setup.
- Run `flutter doctor -v` and fix everything it reports for Windows.

**Both:** the same Flutter version. Record it in `CLAUDE.md` after milestone 0.

## Milestones

Each milestone ends with its acceptance checks passing and a commit. Do not start the next one before that.

### M0 Skeleton and spikes (Mac, then Windows)

- Create the repository with the layout in `04-architecture.md` section 2. Copy this handover into `docs/` and `content/` into `app/assets/content/`.
- `packages/core` with one passing test. `app` showing an empty Today screen.
- Pin package versions after reading each package page. Record them in `CLAUDE.md`.
- **Spikes, on each platform:**
  1. Speech: say one word in a British English voice.
  2. Reminder: a scheduled notification one minute ahead with the app closed; find out whether Windows can repeat daily.
  3. Sound: play a short sound on a tap and measure tap-to-sound delay.
  4. Motion: a screen with 30 staggered moving elements and a colour wash; record frame times in profile mode.
- Write every spike result into `CLAUDE.md`.

Accept: `flutter test` passes; the app launches on Mac, in the iOS simulator and on Windows; all four spike results are written down with numbers.

### M1 Core rules and engine (either machine)

- Models, content loader and validator, streak and rest tokens, Sixty and Span generators.
- The rating engine, target difficulty, review scheduler, day planner and mistake classifier from `08-advanced-engine.md`, each behind an interface.
- The simpler rules from `03-game-specs.md` sections 2 to 4 implemented behind the same interfaces as the fallback.

Accept: unit tests cover each rule with at least one normal and one edge case (rating clamps, empty bank, no due reviews, token use, midnight, time zone change). A simulated 60-day run of a player who gets 85% right ends with a stable level and no item starvation.

### M2 Vertical slice: one event at full quality (Mac)

- Database (schema in `04-architecture.md` section 4), Today screen, result screen.
- The motion tokens and sound service from `07-experience-and-motion.md`.
- **Dictation only**, with every signature moment: intro, typing on tiles, check sequence, run marker, round end, level change, sound, and haptics on the iPhone simulator where possible.

Accept: the performance budgets in `07-experience-and-motion.md` section 9 hold on the Mac. **The owner plays it and says it meets the bar.** Do not continue without that.

### M3 The other five events, Skills and Notebook (Mac)

- Gap, Either Or, Trim, Sixty, Span to the same standard, reusing the slice's parts.
- Skills, Notebook and Insights screens. Export and import.

Accept: a full day's session can be played on Mac with the keyboard only and in the iOS simulator by touch; quitting mid-event keeps earlier events; export then import on a clean install restores everything; reduced motion works in every event.

### M4 Routine (Mac)

- Onboarding: focus skill, anchor sentence, reminder time, placement round.
- Reminders, second nudge, cancel on completion.
- Rest tokens, ten-week strip, word of the day, the day-complete moment.
- Settings.

Accept: product spec acceptance criteria 1, 2, 5 and 6 pass on Mac and the iPhone simulator.

### M5 First programmes and reasoning (Mac)

The owner's main aim. Build in this order, each to the standard set at M2:

1. The Learn track and its starter deck (`09-raising-intelligence.md` section 3.1).
2. **Palace**: baseline, route building, place-and-walk, delayed recall, retests (`10-ability-training.md` section 3).
3. **Digest**: read, recite, review, explain, keep, check later (`10` section 4).
4. Odds, Flaw and Sure, with their content schemas added to `06-content-guide.md` first (`09` sections 3.2 to 3.4).
5. The **decision journal** and the Decide programme's lessons (`10` section 5).
6. The Programmes screen, the programme slot on Today, and the "What the evidence says" page (`09` section 3.8).

Accept: a Palace session, a Digest session and a journal entry with a later review can each be completed on Mac and in the iOS simulator; baselines are stored and a retest shows beside them; every generated problem type has unit tests proving its answer; every Sure statement stores a source; pasted texts and journal entries appear in no log; no screen makes a claim missing from `09` or `10`.

### M6 Windows pass (Windows)

- Pull, build, run the manual checklist below.
- Fix only what differs on Windows: window sizing and minimum size, hover and focus states, keyboard hints, number-pad keys, voice selection, reminders, sound latency, export file dialog, long-text entry in Digest and the journal.
- Check the performance budgets on the laptop's own screen.
- Package for personal use (a release folder zip is enough; MSIX is optional).

Accept: every product spec acceptance criterion passes on Windows; no change to `packages/core` behaviour without a test; changes arrive as a pull request from a `windows` branch.

### M7 iPhone install and widget (Mac)

- Sign and install on the real iPhone. Record how long the signing lasts.
- Haptics and the 120 Hz budget on the device.
- WidgetKit widget through `home_widget`: streak, and word of the day.

Accept: reminder and widget work on the phone with the app closed.

### M8 Remaining events and programmes (Mac, then a Windows check)

One at a time:

1. **Patterns**: Signal, Rule and pattern decks (`10` section 6).
2. **Glance** and the Speed block (`09` section 3.5). Verify display timing in whole frames on each device first.
3. The transfer check (`09` section 3.7).
4. Cases for the Decide programme (`10` section 5).
5. Chain, labelled experimental (`09` section 3.6).
6. The six events in `08-advanced-engine.md` section 9.

Accept: each passes the same checks as M3 and M5 and the owner's sign-off.

### M9 Content expansion (either machine)

- Grow the banks to the targets in `06-content-guide.md` following its rules, and write the bundled Digest passages, Decide lessons and cases, and the Palace word list. Every new item passes the validator and is read by the owner before it ships.

Accept: at least 60 days of new Dictation words and 30 days of each other bank at one session a day; 30 Digest passages; 8 Decide lessons and 8 cases.

### M10 Later

Sync folder, content written by Claude with a review queue, automatic comparison of recall against the text in Digest. Not planned in detail.

## Manual checklist per platform

Run after M3, M4, M5 and M6 on each platform that milestone touches.

1. Fresh install, complete onboarding, finish the first session.
2. Network off: finish a session.
3. Misspell a word on purpose; advance the device date; confirm it returns when due.
4. Miss a day with a token held, then two days without; check the streak both times.
5. Set a reminder two minutes ahead, close the app, wait.
6. Switch the system to dark appearance and to the largest text size; play one event.
7. Turn on reduced motion; play one event; nothing shakes, flies or scales.
8. Play every event without the mouse (Mac, Windows).
9. Record a DevTools trace of one full session; no frame over budget.
10. Export, delete the app's data, import, compare the Skills screen.

## Working across the two machines

- One GitHub repository. The Mac pushes to `main`; Windows works on `windows` and opens pull requests.
- Never edit generated platform folders (`ios/`, `macos/`, `windows/`) from the other machine.
- Line endings: add a `.gitattributes` with `* text=auto` on the first commit.
- After each milestone, update the "Current state" section of `CLAUDE.md` so the other machine's session starts informed.
