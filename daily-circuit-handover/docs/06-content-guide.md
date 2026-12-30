# 06 Content guide

## What ships in this handover

| File | Items | One session uses | New material lasts about |
|---|---|---|---|
| `content/spelling.json` | 73 words (20 level 1, 26 level 2, 27 level 3) | 6 | 12 days |
| `content/vocabulary-gap.json` | 36 sentences (12 per level) | 8 | 4 rounds |
| `content/usage.json` | 42 sentences | 10 | 4 rounds |
| `content/trim.json` | 28 sentences | 6 | 4 rounds |

This is a seed, enough to build and test with. Items repeat once a bank is used up, which is acceptable for testing and not for daily use. Milestone 9 expands the banks.

All items were written for this project. A script checked them for structure (word pattern, one gap per sentence, three distinct wrong options, no duplicate ids). **Nobody other than the author has proofread them.** The owner should read through each file once.

## Targets for milestone 9

| Bank | Target | Why |
|---|---|---|
| Spelling | 400 words, spread evenly over the three levels | 60 days of new words, on top of reviews |
| Vocabulary gap | 250 sentences | 30 rounds |
| Usage | 150 sentences covering at least 50 distinct rules | 15 rounds, each rule seen three ways |
| Trim | 120 sentences | 20 rounds |

## Schemas

**Spelling**
```json
{ "id": "sp-accommodate", "word": "accommodate", "level": 2, "meaning": "to provide room for" }
```
- `word`: lowercase letters only, 4 to 14 letters, no hyphen, no proper noun.
- `meaning`: at most 10 plain words, must not contain the word or a form of it.
- `level`: 1 everyday, 2 advanced, 3 expert.
- British English. Leave out any word spelled differently in American English (colour, licence, manoeuvre, judgement) unless open decision 3 is settled.

**Vocabulary gap**
```json
{ "id": "gap-014", "sentence": "Her explanation was so ___ that even beginners followed it.", "answer": "lucid", "wrong": ["opaque", "verbose", "terse"], "level": 2 }
```
- Exactly one `___`.
- The sentence must contain a cue that rules out every wrong word. Test: read it with each wrong word; none may make sense.
- Wrong words are the same part of speech as the answer and fit grammatically, including "a" or "an" before the gap.
- One answer per bank: no two items share an `answer`.

**Usage**
```json
{ "id": "use-003", "sentence": "There are ___ faults on line two than on line one.", "correct": "fewer", "wrong": "less", "rule": "Fewer for things you can count." }
```
- Only pairs where one form is wrong in standard written English. Leave out pairs that are a matter of style or differ between British and American use.
- `rule` is one sentence of at most 14 words and names the reason.

**Trim**
```json
{ "id": "trim-001", "marked": "We made {advance} plans for the visit.", "cut": ["advance"], "result": "We made plans for the visit." }
```
- Each word in braces is redundant because another word in the sentence already says it.
- Exactly one correct set. Leave out sentences where either of two words could go ("closed manually by hand").
- The sentence must still be grammatical after the cut. `result` is that sentence.

## Authoring rules

1. Write original sentences. Do not copy items from Elevate, other apps, textbooks or test papers.
2. Neutral, everyday or workplace subject matter. No real people, brands, politics or religion.
3. No item depends on knowing another item.
4. Ids are permanent and never reused.
5. Every new item passes `tool/validate_content.dart` and is read by the owner before release.

## Validator checks (to implement in `tool/validate_content.dart`)

- JSON parses and matches the schema; ids unique across all banks.
- Spelling: word pattern, no duplicate words, meaning does not contain the word.
- Gap: one gap, three wrong words, all four options distinct, no duplicate answers in the bank.
- Usage: one gap, `correct` differs from `wrong`, rule length.
- Trim: `cut` equals the braced words in `marked`; `result` equals `marked` with the braced words removed and spacing tidied.
- Level counts per bank printed as a summary.

## Using Claude to draft more items

Drafting with Claude is fine for milestone 9, with a person reviewing. Ask for small batches (20 at a time), give it this guide, the schema and the list of words already used, run the validator, then read every item. For spelling, check each word against a dictionary: a confidently misspelled "correct" word would teach the wrong thing.

## Banks still to be defined

The Reasoning events (Odds, Flaw, Sure), the Learn starter deck, the programmes in `10-ability-training.md` (Palace word list, Digest passages, Decide lessons and cases) and the six events in `08-advanced-engine.md` section 9 have no content yet. Before building each, add its schema and validator checks to this guide. Rules that already apply: Odds answers are computed in code or verified by hand with the working stored in the item; every Sure statement stores a source and must not be something that changes over time; Flaw items include one sound argument in six.
