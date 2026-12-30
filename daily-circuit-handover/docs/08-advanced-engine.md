# 08 Advanced engine

What makes this more advanced than a fixed set of levels: difficulty set per item, reviews scheduled by a memory model, plans built from what is weak and due, and insight into the kinds of mistake you make.

**Status against `03-game-specs.md`:** this document replaces its section 2 (level updates), section 3 (item selection) and the box schedule in section 4. Those simpler rules are what the prototype runs and remain the fallback if this engine is not ready. Everything here lives in `packages/core` with unit tests.

## 1. Ratings

- The player has one **rating** per event, starting at 1000 or at the placement result.
- Every bank item has a **difficulty** on the same scale, seeded from its authored level: level 1 = 900, level 2 = 1200, level 3 = 1500.
- Chance of a right answer: `p = 1 / (1 + 10 ^ ((difficulty - rating) / 400))`.
- After each answer with outcome `s` (1 right, 0 wrong): `rating += K * (s - p)`.
  - `K` = 32 for the first 30 answers in an event, then 16.
- Item difficulties move slowly from the same answer: `difficulty -= 4 * (s - p)`. With one player this is noisy, so the small step is deliberate.
- The displayed **level** is `clamp((rating - 600) / 120, 1, 10)`, to one decimal.

## 2. Target difficulty

Aim for the player to get about **85%** right.

- The source for 85% is Wilson et al. 2019 (Nature Communications, DOI 10.1038/s41467-019-12552-4). It was derived for simple two-choice learning in models, not for adults learning spelling, so treat it as a sensible starting point. Make the target a setting in code (`targetSuccess = 0.85`) and review it after a month of real data.
- Item choice: prefer items whose `p` is closest to the target, which is a difficulty about 300 below the player's rating. Add a small random spread so sessions vary.
- Each round also includes one **stretch** item at `p` near 0.5 and, when available, up to three **due reviews** (section 3).

## 3. Review scheduling

Replace the fixed 1, 3, 7, 16 day boxes with **FSRS** (Free Spaced Repetition Scheduler).

- Dart packages found: `fsrs` 2.0.1 (pure Dart port of the reference implementation) and `fsrs_dart` 0.3.0 (wraps the Rust engine). Prefer the pure Dart one unless it proves unmaintained. Verify its licence and current version first.
- A card is created when an item is first answered wrong, in Dictation, Gap and Either Or.
- Grade from each later answer:

| Outcome | Grade |
|---|---|
| Wrong | Again |
| Right, with the first-letter hint or slower than twice the player's median time for that event | Hard |
| Right | Good |
| Right, faster than half the median | Easy |

- Desired retention: start at the package default and record the value in `CLAUDE.md`.
- If the package cannot be used, fall back to the box schedule in `03-game-specs.md` section 4 behind the same interface (`ReviewScheduler`).

## 4. Generated events

Sixty and Span have no item bank. Map rating to the generator level (`level` as displayed) and update the rating once per round:

- **Sixty:** `s = clamp(solved / 12, 0, 1)` against `p = 0.85`, with `K` scaled by 4 because it is one update per round.
- **Span:** `s = 1` if the longest string recalled is at least the starting length plus one, `0.5` if equal, else `0`.

## 5. Response time

Record milliseconds from prompt shown to answer committed, for every item.

- Used for the FSRS grade (section 3) and for a **fluency** figure on the Skills screen: the share of right answers given faster than the player's own median.
- Never used to mark a right answer wrong.
- Dictation time excludes time while the word is being spoken.

## 6. Day planner

Replaces the three-slot rule in `02-product-spec.md` section 5 once ratings exist. For each event compute:

`priority = 1.0 * weakness + 0.6 * staleness + 0.8 * due + focus`

- `weakness`: how far its level is below the player's mean level, scaled 0 to 1.
- `staleness`: days since last played, capped at 7, scaled 0 to 1.
- `due`: reviews due in that event, capped at 6, scaled 0 to 1.
- `focus`: 1.0 for the focus skill's events, else 0.

Take the highest priorities for the session length, with no skill appearing twice unless the session has more slots than skills. Fixed once per day.

## 7. Mistake analysis

Classify every wrong answer and show patterns in the Notebook.

- **Spelling:** compare the typed word with the correct one by edit operations and tag: missed double letter, extra double letter, vowel swap, letter order, silent letter, ending (for example -ible and -able, -ence and -ance). Show "You most often miss double letters" with the words concerned.
- **Usage:** group by rule.
- **Maths:** group by kind of sum (percentages, division, and so on) with average time.

When a pattern holds across at least five misses, the planner adds weight to items carrying that tag.

## 8. Insights screen

A weekly view, built only from stored data:

- Level per skill with the change over 7 and 30 days.
- Accuracy against the 85% target per event.
- Fluency per event.
- The three most common mistake patterns.
- Days and time of day trained, against the anchor time.

No comparisons with other people and no made-up percentile.

## 9. More events

Six more events take the app from 6 to 12 and add two skills. Build them after the first six meet the bar in `07-experience-and-motion.md`. All are original; each needs its own content bank and schema added to `06-content-guide.md` before work starts.

| Event | Skill | Rule in one line | Answer mode | Content risk |
|---|---|---|---|---|
| Recall | Reading | Read a short passage against a clock, then answer from memory | Typed and pick | Passages must be original |
| Echo | Listening | A sentence is spoken once; type it back | Typed | Needs a good voice on every platform |
| Ballpark | Maths | Place an estimate on a number line; closer scores more | Drag or type | Generated |
| Shades | Vocabulary | Put three or four near-synonyms in order of strength | Drag to order | Orderings must be uncontroversial |
| Pairs | Memory | Learn name and role pairs, recall them after two other items | Typed | Generated from name and role lists |
| Stress | Speaking | Tap the stressed syllable of a word, then hear it | Tap | Every item checked against a dictionary |

Further events that come from the evidence review (Odds, Flaw, Sure, Glance, Chain) are specified in `09-raising-intelligence.md`.

A microphone-based speaking event is **not** planned: speech recognition support on Windows was not confirmed in research.

## 10. Later: content written by Claude

An optional online feature for a later version, never required for a session: request fresh items through the Claude API, validate them with `tool/validate_content.dart`, hold them in a review queue in the app, and add them to the bank only after the owner approves each one. Needs the owner's own API key, stored in the system keychain and never in the repository.
