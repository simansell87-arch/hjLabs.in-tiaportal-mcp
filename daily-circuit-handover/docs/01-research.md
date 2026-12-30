# 01 Research

Researched 30 December 2026 from public web sources. Each claim is tagged:
**[S]** = stated by a source listed at the end, **[A]** = our own analysis or decision.
Nothing here was checked inside the Elevate app itself. Where sources disagree, both are given.

## 1. What Elevate does (the approach to follow)

| Element | What sources say | Tag |
|---|---|---|
| Landing screen | The app opens on a **Today** tab with the streak, workouts, daily puzzles, recent and favourite games, and Words of the Day. | [S1] |
| Daily workout | A recommended session built from "past performance and current rankings in each game". Free tier: one three-game workout a day. Store listing: choose between 3 and 5 games. An older parent guide says 5 games. | [S1][S2][S3] |
| Skill groups | Games are organised as Writing, Speaking, Reading, Math and Memory. | [S1][S3] |
| Library size | "40+ games" (developer claim; no itemised list found). | [S2][S4] |
| Onboarding | Pick the skills you want to improve, take a short assessment, receive a baseline score. | [S3] |
| Composite score | "EPQ" (Elevate Proficiency Quotient). One review gives a 0 to 5000 range and says it also reflects consistency and game variety. It is used to set difficulty. Its validity as a measure of ability is described as an open question. | [S5] |
| Adaptive difficulty | Difficulty progresses with performance; workouts adapt as abilities strengthen. | [S2] |
| Streak | A full workout or one puzzle a day keeps the streak. Each account gets two streak freezes. | [S1][S6] |
| Word of the day | Daily push notification plus a home screen widget. A second widget shows the streak. | [S6] |
| Study material | A Study section unlocks after five daily sessions. | [S1] |
| Gamification | Quests, leagues, XP, badges, coins. | [S1][S6] |
| Platforms | iOS and Android. No Windows or Mac desktop version was found. | [S7] |
| Price model | Free tier plus subscription. | [S1][S2] |

**Takeaway [A]:** the approach is a short daily session, chosen for you, in fixed skill groups, with per-game adaptive difficulty, one visible streak, and a daily word delivered outside the app. That is the shape to follow. The individual games, their names, art, wording and content are Elevate's own and must not be copied.

## 2. Does this kind of training work?

- **Broad claims are not supported.** The 2016 review by Simons et al. examined 132 papers cited by brain-training companies and found "little evidence for broad transfer from brain-training tasks to other tasks". People do improve on the tasks they practise. [S8]
- **Elevate's own figure.** The company reports that users improved 69% more than a control group over four weeks. No independent replication was found, and one guide describes it as an internal, company-funded study measuring tasks close to the training. A 2025 JMIR paper on 3,367 Elevate users reports self-reported improvement, not measured skill gains. [S9]
- **What does have strong support:** practice testing (retrieving an answer instead of recognising it) and distributed practice (spacing reviews over days) are the two study techniques rated "high utility" in Dunlosky et al. 2013. Effects are stronger with correct-answer feedback. [S10]

- **How hard should it be?** Wilson et al. 2019 derive an optimal training accuracy of about 85% for simple two-choice learning in models. It has not been shown for adults learning spelling, so it is used here as a starting target that can be tuned. [S24]

A fuller review of what can raise or protect intelligence, including trials reported in 2025 and 2026, is in `09-raising-intelligence.md`.

**Design consequence [A]:**

1. Train the real target skills directly: spelling, vocabulary, usage, concise writing, mental arithmetic. Improvement in those is the goal in itself. The app must not claim to raise general intelligence.
2. Prefer **typed or produced answers** over picking from options wherever the platform allows.
3. Every missed item returns on a spaced schedule until it is known.
4. Always show the correct answer after an attempt.

## 3. Making it a daily routine

- **Habit formation takes weeks and varies a lot.** Lally et al. 2010: median about 66 days to reach automaticity, range 18 to 254 days. Missing a single day did not measurably harm habit formation; being very inconsistent did. [S11]
- **If-then plans work.** Gollwitzer and Sheeran 2006, 94 tests: forming an "if situation X, then I will do Y" plan had a medium-to-large effect on goal attainment (d = 0.65). [S12]

**Design consequence [A]:**

1. Onboarding asks for an anchor and a time: "After *[my morning coffee]* I will do my circuit." The reminder fires at that time.
2. A session is three events and about five minutes, so it fits after the anchor.
3. A missed day is forgiven once (rest token), because one miss does not break a habit. Two in a row ends the streak.
4. Show progress over a ten-week run, not only the streak number, because the first weeks matter most.

## 4. Where this app should differ from Elevate

| Area | Elevate (per sources) | This app |
|---|---|---|
| Platforms | iOS, Android | iPhone, Mac, Windows |
| Answer mode | Mostly game-style selection (not verified in app) | Typed and produced answers first |
| Review of mistakes | Not described in sources | Spaced review of your own errors |
| Score | Composite EPQ | One level per skill, 1 to 10, with the rule visible |
| Gamification | Leagues, coins, quests, XP | Streak and rest tokens only (single user) |
| Cost | Subscription | Personal build, no subscription |
| Claims | Marketing claims of improvement | States plainly what is and is not supported |
| Difficulty | Adaptive per game | Rated per item, aimed at about 85% success (`08-advanced-engine.md`) |
| Mistakes | Not described in sources | Classified by kind, shown as patterns, fed back into the plan |
| Feel | Animated games (not viewed for this handover) | A stated motion, sound and performance bar (`07-experience-and-motion.md`) with an owner sign-off gate |

## 5. Platform findings for the build

| Topic | Finding | Tag |
|---|---|---|
| Flutter targets | Windows stable since Flutter 2.10, macOS stable since Flutter 3, iOS supported. Windows 10 and 11, x64 and Arm64. | [S13] |
| Flutter version | 3.41 was stable in February 2026. A 3.47 release (reported August 2026) made Impeller the default renderer on macOS and Windows; it already was on iOS. Check `flutter --version` on the day. | [S13][S19] |
| Intel Macs | Flutter docs warn that Intel (x64) macOS support is being phased out. Check the MacBook Pro's chip. | [S13] |
| Windows toolchain | Visual Studio with the "Desktop development with C++" workload. One Flutter page says to allow 26 GB. | [S14] |
| Notifications | `flutter_local_notifications` 22.x supports Windows (added in 19.5.0) and needs Flutter 3.38.1 or newer. Older API docs say a Windows scheduled notification fires once and does not repeat. | [S15] |
| Speech | `flutter_tts` 4.2.x supports iOS, macOS, Android, Web and Windows. | [S16] |
| Database | `drift` (SQLite) covers iOS, macOS and Windows; from 2.32.0 SQLite is bundled. Newest docs found: 2.35.3. | [S17] |
| iOS widget | The `home_widget` package and Google's codelab cover a WidgetKit widget fed by Flutter through an App Group. | [S18] |
| Animation | `flutter_animate` (4.5.2 seen) lists iOS, macOS and Windows. `rive` (0.14.x seen) lists all three for authored interactive animation. | [S20] |
| Sound effects | Flutter's cookbook uses `flutter_soloud` for low-latency sound; it lists iOS, macOS and Windows. `audioplayers` also covers them but its low-latency support per platform was not confirmed. | [S21] |
| Review scheduling | FSRS has Dart packages: `fsrs` 2.0.1 (pure Dart) and `fsrs_dart` 0.3.0 (Rust engine). Licences not checked. | [S22] |
| Speech recognition | `speech_to_text` has a separate Windows implementation package; how well recognition works there was not confirmed. No microphone feature is planned. | [S23] |

Package versions above are what search returned, not what is current. The build session must read each package's page before pinning.

## 6. Not researched

- Elevate's individual games and screens. Deliberately not studied, to keep this app original. The owner has the app; this session could not and did not open it.
- App Store or Microsoft Store submission rules. The plan is a personal build, not a store release.
- Availability of the working name "Daily Circuit" as a trademark or store name.

## Sources

- [S1] Elevate support, "How do I use the app?" and "What's included in the free version": https://support.elevateapp.com/hc/en-us/articles/4402924805275-How-do-I-use-the-app
- [S2] App Store listing: https://apps.apple.com/us/app/id875063456
- [S3] Internet Matters parent guide: https://internetmatters.org/advice/apps-and-platforms/skills-building/elevate
- [S4] Elevate blog: https://elevateapp.com/blog/achieve-goals-2025-elevate
- [S5] UNC iApps review (2015): https://iapps.web.unc.edu/2015/04/10/elevate-review-brain-training-that-works/ and Food & Nutrition review: https://foodandnutrition.org/march-april-2015/elevate-version-1-15/
- [S6] Elevate support, widgets, Words of the Day, streak freeze: https://support.elevateapp.com/hc/en-us/articles/38577123514395-Elevate-Widgets , https://support.elevateapp.com/hc/en-us/articles/37692879681563-Words-of-the-Day , https://support.elevateapp.com/hc/en-us/articles/28507604797595-What-is-a-streak-freeze
- [S7] TechRadar: https://www.techradar.com/computing/websites-apps/elevate
- [S8] Simons et al. 2016, Psychological Science in the Public Interest 17(3), DOI 10.1177/1529100616661983. Summary: https://www.psychologicalscience.org/publications/brain-training.html
- [S9] Elevate features page: https://elevateapp.com/features ; JMIR Formative Research 2025: https://formative.jmir.org/2025/1/e80027/PDF ; guide describing the 69% study: https://neurosity.co/guides/best-brain-training-apps-2026
- [S10] Dunlosky et al. 2013, Psychological Science in the Public Interest 14(1), 4-58. Summary: https://www.kent.edu/kent/news/success/all-study-strategies-not-created-equal-according-kent-state-researchers
- [S11] Lally et al. 2010. Summaries: https://www.ucl.ac.uk/news/2009/aug/how-long-does-it-take-form-habit and https://www.surrey.ac.uk/news/does-it-really-take-66-days-form-habit-we-asked-expert-dr-pippa-lally
- [S12] Gollwitzer and Sheeran 2006, Advances in Experimental Social Psychology 38, 69-119: https://www.socmot.uni-konstanz.de/publications/implementation-intentions-and-goal-achievement-meta-analysis-effects-and-processes
- [S13] Flutter supported platforms: https://docs.flutter.dev/reference/supported-platforms ; Flutter 3.41 post: https://flutter.dev/blog/whats-new-in-flutter-3-41
- [S14] Flutter Windows setup: https://docs.flutter.dev/platform-integration/windows/setup
- [S15] https://pub.dev/packages/flutter_local_notifications
- [S16] https://pub.dev/packages/flutter_tts
- [S17] https://drift.simonbinder.eu/platforms and https://pub.dev/packages/drift
- [S18] https://codelabs.developers.google.com/flutter-home-screen-widgets and https://pub.dev/documentation/home_widget
- [S19] https://docs.flutter.dev/perf/impeller and https://flutter.dev/blog/whats-new-in-flutter-3-47
- [S20] https://pub.dev/packages/flutter_animate/versions and https://pub.dev/packages/rive
- [S21] https://docs.flutter.dev/cookbook/audio/soloud , https://pub.dev/packages/flutter_soloud , https://pub.dev/packages/audioplayers
- [S22] https://pub.dev/packages/fsrs and https://pub.dev/packages/fsrs_dart/changelog
- [S23] https://pub.dev/packages/speech_to_text
- [S24] Wilson, Shenhav, Straccia and Cohen 2019, Nature Communications, DOI 10.1038/s41467-019-12552-4: https://pmc.ncbi.nlm.nih.gov/articles/PMC6831579
