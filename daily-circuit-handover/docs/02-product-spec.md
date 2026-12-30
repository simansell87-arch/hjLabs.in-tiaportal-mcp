# 02 Product spec

Working name: **Daily Circuit** (not checked for availability; rename freely).

## 1. Purpose

A personal daily trainer for spelling, vocabulary, written usage, mental arithmetic and working memory. One short session a day, chosen by the app, hard enough to stretch and short enough to keep doing. Single user, no account, works offline.

**The bar:** it must feel better and more advanced than Elevate: animated, responsive, with sound, and with a smarter engine underneath. `07-experience-and-motion.md` and `08-advanced-engine.md` define that and are binding.

**Not in scope:** leagues, friends, coins, ads, subscriptions, and any claim not supported by `09-raising-intelligence.md` (in particular, no promise of a higher IQ).

## 2. The daily loop

1. A reminder fires at the time the user chose, worded with their own anchor ("After coffee: today's circuit, 5 minutes").
2. The app opens on **Today**: streak, today's three events, one button.
3. The user plays the three events back to back (about five minutes in total).
4. A result screen after each event shows the score, the level change and every miss with its correction.
5. After the third event the day is marked complete. The app says so and stops asking.
6. Missed items are scheduled to return on later days.

Extra practice of any event is always available under **Skills**, but never required and never counted against the user.

## 3. Screens

| Screen | Content | Primary action |
|---|---|---|
| Onboarding (first run) | Focus skill, routine anchor and time, placement round | Start |
| Today | Streak number, ten-week run strip, three event lanes with status, the current programme's next session, word of the day | Start or continue |
| Programmes | The five programmes, the one in progress, baselines and retests | Start a session |
| Journal | Decision journal entries and those due for review | Add or review |
| Event | One event in play | Answer |
| Result | Score, level change, misses with corrections | Next event |
| Skills | One card per skill: level 1 to 10, trend line, practise buttons | Practise |
| Notebook | Words due for review with due date, usage rules missed, mistake patterns, word-of-the-day history | Review now |
| Insights | Weekly view: level changes, accuracy against target, fluency, most common mistakes | None |
| Settings | Reminder time, anchor text, session length (3, 4 or 5), focus skill, voice, export and import | Save |

Navigation: four destinations (Today, Programmes, Skills, Notebook) plus Settings. Insights opens from Skills; the Journal opens from Programmes. Bottom bar on iPhone, side rail on Mac and Windows at widths of 700 px and above.

## 4. Skills and events (version 1)

| Skill | Event | Answer mode | Content source |
|---|---|---|---|
| Spelling | Dictation | Typed | `content/spelling.json` |
| Vocabulary | Gap | Pick 1 of 4 | `content/vocabulary-gap.json` |
| Writing | Either Or | Pick 1 of 2 | `content/usage.json` |
| Writing | Trim | Tap words to cut | `content/trim.json` |
| Maths | Sixty | Typed digits | Generated |
| Memory | Span | Typed digits | Generated |

Full rules for each are in `03-game-specs.md`; how each looks and moves is in `07-experience-and-motion.md` section 6. Six more events (Recall, Echo, Ballpark, Shades, Pairs, Stress) follow in milestone 8: `08-advanced-engine.md` section 9.

The app also carries the evidence-based parts from `09-raising-intelligence.md`: a **Reasoning** skill (Odds, Flaw, Sure, and the experimental Chain), a **Speed** skill (Glance), the **Learn track** for the user's own study material, the four-weekly **transfer check**, and the "What the evidence says" page. Sleep is not logged; the owner tracks it with a wearable.

### Programmes

The owner's stated aim is better recall, pattern recognition, decision making and absorbing of information. Those are trained by **programmes** (`10-ability-training.md`): Palace, Digest, Decide, Patterns and the Speed block. A programme session is 10 to 30 minutes and sits beside the five-minute circuit, one programme at a time. Today shows both: the circuit, and the current programme's next session. The streak depends on the circuit only, unless the owner chooses to include the programme.

## 5. Choosing the day's session

Computed once, at the first open of each local day, then fixed for that day. The rule below is the simple version; the weighted planner in `08-advanced-engine.md` section 6 replaces it once ratings exist.

- **Slot 1:** the focus skill's event (default Spelling: Dictation).
- **Slot 2:** the event of the weakest other skill by level. Tie: the one played least recently.
- **Slot 3:** the event played least recently among those left.
- With session length 4 or 5, continue the slot 3 rule.
- An event never appears twice in a day's plan.

## 6. Difficulty

One level per event, 1.0 to 10.0 in steps of 0.1, starting at 3.0 or at the placement result. A skill's level is the mean of its events. The level is driven by the rating engine in `08-advanced-engine.md` (per-item difficulty, aimed at about 85% success); the simpler rules in `03-game-specs.md` section 2 are the fallback. The rule is shown to the user on the Skills screen in one sentence. There is no hidden composite score.

## 7. Streak and rest tokens

- A day is **complete** when every event in that day's plan has been finished once.
- **Streak** = consecutive complete days ending today, or ending yesterday if today is not complete yet.
- **Rest token:** earned after every 7 consecutive complete days, at most 2 held. A missed day uses one token automatically and the streak continues. The Today screen says when one was used.
- Two missed days with no token left: the streak restarts at 0. The longest streak is kept and shown.
- Day boundary: local midnight. Changing the device clock or time zone never removes a completed day.

## 8. Routine features

- **Anchor sentence** captured at onboarding: "After ___ I will do my circuit." Editable in Settings.
- **Reminder** at the chosen time, every day, skipped if the day is already complete.
- **Second nudge** three hours before midnight if still incomplete. Can be turned off.
- **Ten-week run strip** on Today: 70 cells, complete, token used, missed, future.
- **Word of the day:** one word from the spelling bank at the user's level, shown on Today and (iPhone, later milestone) in a widget. It appears in Dictation within the next three days.

## 9. Acceptance criteria for version 1

1. Fresh install to first completed session in under 8 minutes including onboarding.
2. A normal day's session completes in 4 to 7 minutes.
3. Works with the network off, on all three platforms.
4. Quitting mid-event loses only that event; completed events for the day stay.
5. A word misspelled today is offered again tomorrow, then after 3, 7 and 16 days as it is answered correctly.
6. The reminder arrives at the set time on iPhone, Mac and Windows with the app closed (Windows: see the limitation in `04-architecture.md` section 6).
7. Every event is fully usable with a keyboard on Mac and Windows, and with touch on iPhone.
8. Light and dark appearance both legible; text scales with the system setting.
9. Progress survives an app update.
10. Export produces one JSON file; import on another device restores levels, history, reviews and streak.
11. The performance budgets in `07-experience-and-motion.md` section 9 hold on each real device.
12. With reduced motion on, every event is fully playable and nothing shakes, flies or scales.
13. The owner has signed off the vertical slice (build plan M2) and each later event.
14. Every claim shown in the app can be traced to `09-raising-intelligence.md`.

## 10. Later, not in version 1

- Sync between devices (see `04-architecture.md` section 7).
- Fresh content generated by Claude through the API, reviewed before it enters the bank.

## 11. Open decisions for the owner

These change the build. Defaults are what the plan assumes until told otherwise.

| # | Decision | Default assumed |
|---|---|---|
| 1 | Which devices will you train on? | iPhone daily, Mac and Windows as well |
| 2 | Must progress follow you between devices from day one? | No. Export and import in version 1, sync later |
| 3 | British or American spelling? | British (the content bank avoids words that differ) |
| 4 | Paid Apple Developer membership for the iPhone build? | Not yet. Free signing, which must be re-installed periodically (verify the current limit with Apple) |
| 5 | Name | Daily Circuit, unchecked |
| 6 | Focus skill | Spelling |
