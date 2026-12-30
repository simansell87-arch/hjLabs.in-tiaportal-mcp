# Daily Circuit: handover package

Everything needed to hand the build of a daily brain-training app to Claude Code, first on a MacBook Pro (iPhone and Mac apps), then on a Windows laptop (Windows app). Prepared 30 December 2026.

The app follows the **approach** of Elevate (a short daily session chosen for you, fixed skill groups, adaptive difficulty, a streak, a daily word) with original events and content. It does not copy Elevate's games, names, wording or look, and the builder must keep it that way. The aim is to go beyond it in three ways: it runs on Mac and Windows as well as iPhone, its engine rates every item and schedules your own mistakes for review, and it has a written quality bar for animation, sound and smoothness.

## Read in this order

| File | What it is |
|---|---|
| `docs/01-research.md` | What Elevate does, what the evidence says, platform findings, with sources |
| `docs/02-product-spec.md` | What to build, the daily loop, acceptance criteria, **open decisions** |
| `docs/03-game-specs.md` | Exact rules for the six events and the difficulty maths |
| `docs/04-architecture.md` | Stack recommendation, layout, data model, per-platform services |
| `docs/05-build-plan.md` | Prerequisites for each machine, milestones, manual test checklist |
| `docs/06-content-guide.md` | Content schemas, authoring rules, what ships and how long it lasts |
| `docs/07-experience-and-motion.md` | The quality bar: animation, sound, haptics, per-event presentation, performance budgets |
| `docs/08-advanced-engine.md` | Per-item difficulty ratings, memory-model review scheduling, mistake analysis, six more events |
| `docs/09-raising-intelligence.md` | What the evidence says can raise or protect intelligence, and the features built on it |
| `docs/10-ability-training.md` | Programmes for recall, pattern recognition, decision making and absorbing information, with the evidence for each |
| `docs/owner-notes.md` | A short sheet for you to fill in: open decisions and how the app should feel |
| `CLAUDE.md` | Project instructions to place at the root of the new repository |
| `prompts/mac-kickoff.md` | First message to give Claude Code on the MacBook Pro |
| `prompts/windows-kickoff.md` | First message to give Claude Code on the Windows laptop |
| `content/*.json` | Seed content: 73 spellings, 36 vocabulary sentences, 42 usage sentences, 28 trim sentences |
| `prototype/index.html` | A working single-file reference of all six events. Open it in any browser |

## How to use it

1. Fill in `docs/owner-notes.md`: the six open decisions and five questions on how the app should feel.
2. On the MacBook Pro: install the prerequisites in `docs/05-build-plan.md`, create an empty folder and Git repository, copy this package into it, start Claude Code there and paste `prompts/mac-kickoff.md`.
3. Let it work milestone by milestone (M0 to M5). At M2 it builds one event to full quality and stops for you to play it and approve the standard. Push to GitHub after each milestone.
4. On the Windows laptop: install the prerequisites, clone the repository, start Claude Code and paste `prompts/windows-kickoff.md` (M6).
5. Back on the Mac for the iPhone install and widget (M7), the remaining events and programmes (M8), then content expansion (M9).

## What has and has not been verified

- **Verified:** the prototype loads and every event starts, answers and gives feedback in a headless browser test with no script errors. The content files pass a structural check.
- **Not verified:** nothing has been built in Flutter. Package versions are from web search, not from a build. The content has not been proofread by a second person. The name is unchecked. The iPhone signing period for a free Apple ID is not confirmed here.

## The honest scope

Practising spelling, vocabulary, usage and arithmetic makes you better at spelling, vocabulary, usage and arithmetic. Nothing has been shown to reliably raise an adult's underlying general intelligence through an app. `docs/09-raising-intelligence.md` sets out what does have evidence, and the app builds on it: a Learn track for real study (the best-supported route), reasoning events on probability, argument flaws and calibration, a speed-of-processing event, and a four-weekly check on tasks you never practise to see whether anything is transferring. `docs/10-ability-training.md` adds programmes aimed at the four abilities you named: a memory palace course for recall, read-recite-review for absorbing information, debiasing practice and a decision journal for decision making, and mixed-example training for pattern recognition. Those effects are real and in some cases large, but they need 10 to 30 minutes a session over weeks, not five minutes. The app makes no claim beyond that document.
