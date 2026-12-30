# 09 Can anything raise general intelligence, and what goes into the app

Researched 30 December 2026 from public sources, mostly abstracts, press summaries and review pages; full papers were not read. **[S]** marks a sourced claim, **[A]** our own analysis or design decision. This is not medical advice.

## 1. Short answer

Nothing has been shown to reliably raise an adult's underlying general intelligence through an app. Several things do have evidence for raising measured ability, protecting it, or improving how well you reason with what you have. They differ a lot in strength.

| Approach | What the evidence shows | Strength | In the app? |
|---|---|---|---|
| **Sustained education** | About 1 to 5 IQ points per extra year of education, across 142 effect sizes and over 600,000 people; effects lasted across the lifespan. The authors call it "the most consistent, robust, and durable method yet to be identified". Commentators note IQ scores and general intelligence are not the same thing. [S1] | Strongest | Yes: Learn track |
| **Speed-of-processing training** | ACTIVE trial, 2,802 adults aged 65 and over, started 1998. Twenty-year follow-up: speed training plus booster sessions was linked to fewer dementia diagnoses (hazard ratio 0.75). No clear effect for memory or reasoning training, or for speed training without boosters. A secondary analysis, in older adults, on dementia rather than intelligence. [S2] | Good, narrow | Yes: Glance |
| **Critical-thinking instruction** | Meta-analysis: a small positive effect on critical-thinking measures (g = 0.30), stable across subjects and durations. [S3] | Moderate, skill-specific | Yes: Flaw |
| **Debiasing training** | A single training session (a game or a video) produced large and lasting reductions in several decision biases. Others treat this as an unusually strong result. [S3] | Moderate, few studies | Yes: Flaw |
| **Probability and calibration training** | In a two-year forecasting tournament, brief probability training improved accuracy, calibration and resolution. [S4] | Moderate, one research programme | Yes: Odds, Sure |
| **Commercial multi-game training** | A company-run trial reported in November 2026: 801 healthy adults, 12 weeks, greater gains than an educational comparison on a separate 12-test battery. Not independently replicated; the company's CEO is the corresponding author. [S5] | New, unreplicated | Informs the transfer check |
| **Relational reasoning training** | A meta-analysis reports a moderate effect on non-verbal IQ (g = 0.57), but from few, small trials with significant limitations; one trial found 8.9 points against a chess control with 49 people. [S6] | Promising, weak | Optional, labelled experimental: Chain |
| **Working-memory training (n-back)** | People improve at the trained task. Against active controls, transfer to fluid intelligence is near zero. [S7] | Evidence against | No |
| **Physical exercise** | An umbrella review of 109 trials in healthy people found the cognitive benefit small and, after correcting for publication bias, negligible. It says nothing about health benefits, which are a separate matter. [S8] | Inconclusive for cognition | Optional log only |
| **Sleep** | Short-term sleep loss strongly increases lapses of attention (effect about -0.78) and affects reasoning accuracy much less. One extra hour of restriction a night for six nights reduced working-memory capacity in one trial. This is about not losing performance, not gaining above your normal. [S9] | Good, protective | Yes: sleep log |
| **Early-childhood programmes** | Gains mostly fade within a year or two after the programme ends. [S10] | Good | Design lesson only |

## 2. What that means for the design [A]

1. **Keep learning hard, real material.** The best-supported route is education, so the app should support genuine study, not replace it.
2. **Train reasoning directly.** Thinking about evidence, probability and your own confidence can be taught, and the gains are in exactly the skills that make someone reason better day to day.
3. **Add a speed-of-processing event,** because it has the only long-term outcome evidence, while being honest that the evidence comes from people over 65 and a larger training dose.
4. **Protect what you have.** Track sleep against performance so the effect is visible in your own data.
5. **Keep going.** Gains fade when the activity stops. The daily routine is the mechanism, not a nicety.
6. **Test yourself honestly.** Measure, on tasks you never practise, whether anything is transferring.
7. **Leave out what the evidence is against.** No n-back, and no claim of a higher IQ.

## 3. New parts of the app

These add a **Reasoning** skill and a **Speed** skill, and three features. They belong to build milestone M7 unless stated. Each new bank needs its schema added to `06-content-guide.md` and items checked by the owner before use.

### 3.1 Learn track (education)

- The user adds what they are actually studying: question and answer cards, typed or imported from a text file, grouped into decks ("Statistics", "German", a course, a book).
- The app schedules them with the same review scheduler as spelling (`08-advanced-engine.md` section 3). Answers are typed or recalled then self-marked.
- A daily session can include a short Learn slot (default 3 minutes) after the three events. It does not affect the streak rule unless the owner turns that on.
- One starter deck ships with the app: **Reasoning toolkit**, about 60 cards on ideas used by the Reasoning events (base rate, expected value, regression to the mean, confounding, sunk cost, sample size).
- The app shows hours studied per week. That number, sustained, is what the education evidence is about.

### 3.2 Odds (Reasoning: probability)

- **Round:** 5 problems. Pick 1 of 4, then a worked explanation in at most three lines.
- Kinds: base rates, conditional probability, expected value, conjunctions, sample size.
- Example: "1 part in 100 is faulty. A test flags 90% of faulty parts and wrongly flags 9% of good parts. A part is flagged. How likely is it to be faulty?" Options: about 9%, about 50%, about 81%, about 90%. Answer: about 9% (0.009 of all parts are faulty and flagged, 0.0891 are good and flagged; 0.009 / 0.0981).
- Example: "A £2 ticket wins £50 one time in 40. What is the average result per ticket?" Answer: a loss of 75p (50 / 40 = 1.25, minus 2).
- Numeric problems can be generated from templates with the answer computed in code; every template is unit-tested.

### 3.3 Flaw (Reasoning: arguments and biases)

- **Round:** 6 short arguments. Pick the flaw from four named options, then a one-line explanation.
- Example: "Sales rose after we changed the logo, so the logo caused the rise." Flaw: what follows is not proof of cause.
- Example: "Nine of the ten pumps that failed were over five years old, so old pumps are far more likely to fail." Flaw: it ignores how many of all pumps are that old.
- Example: "We have already spent £40,000 on this design, so we cannot stop now." Flaw: money already spent is not a reason to spend more.
- One sound argument in every six, so that "no flaw" is a real option.

### 3.4 Sure (Reasoning: calibration)

- **Round:** 10 statements, each true or false, on general knowledge and estimates.
- For each, the user answers and sets a confidence from 50% to 100% in steps of 10.
- Scoring is by Brier score, shown as "how close your confidence was to reality", plus a calibration chart over the last 100 statements: of the things you were 80% sure of, how many were right.
- Statements must be checkable facts with a cited source stored in the item. No opinion, nothing that changes over time.
- Confidence may also be switched on for Gap and Either Or, feeding the same chart.

### 3.5 Glance (Speed)

- An original task built on the published divided-attention speed paradigm used in the ACTIVE trial. It must not copy the artwork, name or screens of any commercial version, and must not use the name of the clinical test.
- **Trial:** a central symbol (one of two) and one peripheral target at one of eight positions appear briefly, followed by a mask. The user says which central symbol it was and where the peripheral target was.
- **Adaptation:** display time starts at 500 ms and follows a staircase (two right in a row: shorter; one wrong: longer). Later stages add distractors around the target.
- **Score:** the display time at which the user is right about three times in four, in milliseconds. Lower is better.
- **Timing accuracy:** display times are whole frames only (16.7 ms steps at 60 Hz, 8.3 ms at 120 Hz). Record the screen refresh rate with every score; scores from different refresh rates are not compared directly.
- **Dose, stated honestly in the app:** ACTIVE used up to ten sessions of 60 to 75 minutes over five to six weeks, with up to four booster sessions at 11 months and again at 35 months, in people aged 65 and over [S2]. The app offers a **Speed block**: 20 minutes, three times a week, for ten weeks (about ten hours), then booster weeks at 11 and 35 months. Whether a block shaped this way gives the same benefit, or any benefit to younger adults, is not known.
- A short Glance round (2 minutes) can also appear as a normal daily event.

### 3.6 Chain (Reasoning: relations) — experimental

- Three-term and four-term relation problems with made-up words, against a clock: "Zel is taller than Mip. Mip is taller than Dax. Is Dax taller than Zel?"
- Relations: more and less, before and after, same and opposite. Generated, with the answer computed in code.
- Off by default. The settings entry says: "Experimental. Early studies suggest gains on reasoning tests; the trials are small."

### 3.7 Sleep and activity log

- One optional question at the start of the day's session: hours slept last night (a slider), and whether you were active yesterday (yes or no).
- Insights shows your own scores on days after short and normal sleep. It reports a difference only after at least 20 days of each.
- No advice beyond showing the data.

### 3.8 Transfer check

- Every four weeks the app offers a 6-minute check made of task types that never appear in daily sessions: number series, syllogisms, and rotated grid patterns (is this the same shape, turned?), all generated in code so that no item repeats.
- Results are plotted over time on their own chart, labelled "tasks you do not practise".
- The app states that scores on any test rise a little just from taking it again, so a small rise proves nothing; a rise that keeps growing across many checks is worth noticing.
- This is the app's own answer to "is it working beyond the games?", from the user's data.

### 3.9 "What the evidence says" page

A plain page in Settings with the table from section 1 in short form and the sources. Every claim the app makes anywhere must be supported by this document.

## 4. Considered and left out

- **N-back and other working-memory trainers.** Evidence is against transfer [S7].
- **Exercise coaching.** Good for health; for cognition in healthy adults the evidence is inconclusive [S8]. A yes or no log only.
- **Supplements, stimulation devices, diets.** Outside an app's remit and not researched here.
- **IQ-test-style puzzles as daily practice.** Practising matrix puzzles raises scores on matrix puzzles. They are used only in the transfer check, unpractised, for that reason.

## 5. Limits of this research

- Abstracts and summaries only. Effect sizes should be checked against the papers before being quoted in the app.
- The 20-year ACTIVE paper's publication year is reported differently by different sources (2025 or 2026).
- The November 2026 commercial trial is a conference report from the company, not yet a peer-reviewed independent result.
- Nothing here establishes that the app's shortened versions of these activities reproduce the published effects.

## Sources

- [S1] Ritchie and Tucker-Drob 2018, Psychological Science: https://pmc.ncbi.nlm.nih.gov/articles/PMC6088505 ; summary: https://www.psychologicalscience.org/news/releases/one-year-of-school-comes-with-an-iq-bump-meta-analysis-shows.html
- [S2] ACTIVE 20-year follow-up, summaries: https://www.patientcareonline.com/view/speed-based-cognitive-training-with-booster-sessions-linked-to-lower-dementia-risk-over-20-years and https://neurosciencenews.com/cognitive-speed-training-dementia-30113/ (DOI given by one source: 10.1002/trc2.70197)
- [S3] Abrami et al. 2015, summarised at https://plato.stanford.edu/archives/win2020/entries/critical-thinking/methods.html ; Morewedge et al. 2015: https://openaccess.city.ac.uk/id/eprint/12324/1/Debiasing_Decisions_PIBBS.pdf
- [S4] Mellers et al. 2014: https://escholarship.org/content/qt4rg4n9vr/qt4rg4n9vr_noSplash_4ff67e56b3dac616e0163b75090705e6.pdf
- [S5] Report of the company-run trial: https://www.news-medical.net/news/20261116/Brain-training-program-Lumosity-improves-overall-cognition-in-clinical-trial.aspx
- [S6] SMART systematic review (May et al. 2022, British Journal of Educational Technology): https://eprints.chi.ac.uk/id/eprint/6201/ ; McLoughlin et al. 2021: https://link.springer.com/article/10.1007/s41465-020-00187-z
- [S7] Melby-Lervåg, Redick and Hulme 2016: https://pmc.ncbi.nlm.nih.gov/articles/PMC4968033 ; Sala et al. 2019: https://livrepository.liverpool.ac.uk/3061251/1/Sala_et_al_2019_Intelligence.pdf ; Soveri et al. 2017: https://link.springer.com/10.3758/s13423-016-1217-0
- [S8] Ciria et al. 2023, Nature Human Behaviour: https://www.nature.com/articles/s41562-023-01554-4.pdf
- [S9] Lim and Dinges 2010: https://pmc.ncbi.nlm.nih.gov/articles/PMC3290659 ; one-hour restriction trial: https://pubmed.ncbi.nlm.nih.gov/30670158/
- [S10] Protzko 2015: https://news.ucsb.edu/2015/016204/fadeout-effect
