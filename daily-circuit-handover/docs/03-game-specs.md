# 03 Game specs

All six events are original designs. `prototype/index.html` is a working reference for every rule below: open it in a browser and play. Where this document and the prototype disagree, this document wins.

How each event looks, moves and sounds is specified in `07-experience-and-motion.md`. This document fixes the rules only.

## 1. Shared rules

- An event is a **round**: a fixed number of items, or a fixed time.
- After each answer the correct answer is shown at once. Right turns the feedback panel green, wrong turns it red, and both carry a word ("Right", "Not quite") so colour is never the only signal.
- "Next" advances. Enter or Space triggers it on desktop.
- "Quit" abandons the round without recording a score. Item-level results already recorded (reviews, seen items) are kept.
- A round ends on a result screen: score, level before and after, list of misses with corrections.

## 2. Level update rules

> **Fallback.** The rating engine in `08-advanced-engine.md` replaces this section and section 3. These rules are what the prototype runs; keep them behind the same interface.

`level` is per event, clamped to 1.0 to 10.0, rounded to 0.1.

| Event | Rule after a round |
|---|---|
| Dictation, Gap, Either Or, Trim | `level += (accuracy - 0.70) * 1.5`, accuracy from 0 to 1 |
| Sixty | `level += clamp((solved - 9) * 0.12 - skips * 0.10, -0.8, +0.8)` |
| Span | `level = (level + clamp((best - 3) * 1.5, 1, 10)) / 2`, `best` = longest string recalled |

**Bands** used to pick items from a bank by their `level` field (1, 2 or 3): event level below 4.0 uses band 1, below 7.5 uses band 2, otherwise band 3.

## 3. Item selection for bank-based events

For a round of `n` items:

1. Up to 3 items from the **carry list** (items missed before; for Dictation, words whose review is due).
2. Fill the rest from the bank, preferring unseen items in the current band, then unseen items in neighbouring bands, then seen items.
3. Shuffle.
4. When fewer than `n` unseen items remain in the bank, clear the seen list.

An item answered right leaves the carry list. An item answered wrong joins it (keep the newest 12).

## 4. Dictation (Spelling)

- **Round:** 6 words.
- **Prompt:** the word is spoken; its meaning and letter count are on screen. Buttons: "Hear the word" (repeat), "Show first letter" (no penalty).
- **Answer:** typed. Autocorrect, autocapitalise, suggestions and spellcheck must all be off on the field. Compare case-insensitively after trimming.
- **Feedback:** wrong shows what was typed above the correct spelling.
- **Spaced review (fallback; FSRS in `08-advanced-engine.md` section 3 replaces it):** a wrong answer puts the word in box 1, due tomorrow. A right answer on a due word moves it up one box with the next due date in 1, 3, 7 then 16 days. A right answer in box 4 retires the word. A wrong answer at any time returns it to box 1.
- **If speech is unavailable:** the event still works from the meaning, letter count and first-letter hint.

## 5. Gap (Vocabulary)

- **Round:** 8 sentences.
- **Prompt:** a sentence with one gap and four words, order shuffled.
- **Answer:** one tap or keys 1 to 4.
- **Feedback:** the sentence is completed with the right word; the chosen wrong word is marked.

## 6. Either Or (Writing: usage)

- **Round:** 10 sentences.
- **Prompt:** a sentence with one gap and two forms (affect or effect, fewer or less).
- **Answer:** one tap, or left and right arrow keys.
- **Feedback:** always shows the one-line rule. A missed rule is added to the Notebook (newest 12).

## 7. Trim (Writing: concision)

- **Round:** 6 sentences.
- **Prompt:** a sentence shown as separate words. The user strikes out every word that adds nothing, then presses Check.
- **Right** only if the struck set equals the item's `cut` list exactly.
- **Feedback:** the trimmed sentence (`result` in the content file).

## 8. Sixty (Maths)

- **Round:** 60 seconds. A bar shows time left.
- **Prompt:** one sum at a time. Answer typed on a number pad (on-screen on iPhone, keyboard digits on desktop).
- The sum advances as soon as the typed number equals the answer. There is no submit key and no penalty for digits typed on the way.
- "Skip" moves on and counts as a miss; the skipped sum and its answer appear on the result screen.
- **Score label:** "N solved".
- **Generator by level** (all answers are non-negative whole numbers):

| Level | Kinds of sum |
|---|---|
| 1 to 2.9 | a + b with 2 to 12; a - b up to 20 |
| 3 to 4.9 | two-digit + and -; single-digit times tables |
| 5 to 6.9 | two-digit x one-digit; exact division; three-digit +/- two-digit |
| 7 to 8.9 | 5, 10, 20, 25, 50 percent of a multiple of 20; teens x teens; exact division by 6 to 12; three-digit subtraction |
| 9 to 10 | 15, 30, 35, 45, 60, 75 percent of a multiple of 20; two-digit x two-digit; three-digit addition; squares of 13 to 25 |

## 9. Span (Memory)

- **Start length:** `clamp(round(3 + level * 0.45), 3, 8)`.
- **Trial:** digits appear one at a time, 700 ms on and 250 ms off. Then the user types them in order. The check is automatic when the typed length matches.
- **Right:** length + 1 (maximum 12). **Wrong:** one strike, length - 1 (minimum 3), and the correct string is shown.
- **Round ends** after 2 strikes or 6 trials.
- **Score label:** "N digits", N = longest string recalled.
- Digits are shown, never spoken, in version 1.

## 10. Placement round (onboarding)

Three short rounds, one each of Dictation (4 words, one from each band plus one extra from band 2), Gap (4 sentences, same mix) and Sixty (30 seconds at level 4). Set starting levels: all right gives 6.0, half gives 3.5, none gives 1.5, linear between. Events not sampled start at 3.0.

## 11. Things the prototype does that the app should not copy

- It stores everything in one browser storage object. The app uses the database in `04-architecture.md`.
- It picks Dictation every day and rotates fixed pairs for the other two slots. The app uses the selection rule in `02-product-spec.md` section 5.
- It has no onboarding, reminders, rest tokens or settings.
