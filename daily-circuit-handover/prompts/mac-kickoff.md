# Kickoff prompt: MacBook Pro

Paste the text below as the first message to Claude Code, started in the folder that holds this package.

---

You are starting the build of Daily Circuit from a prepared handover in this folder.

1. Read `README.md`, then `CLAUDE.md`, then every file in `docs/` in numeric order. Open `prototype/index.html` and read its script: it is the behavioural reference for the six events.
2. Run `flutter --version` and `flutter doctor -v`. Tell me the Flutter version, this Mac's chip, and anything the doctor reports that blocks iOS or macOS builds. Stop and tell me if a prerequisite is missing; do not work around it.
3. Tell me which of the six open decisions in `docs/02-product-spec.md` section 11 you are assuming, in one short list. Carry on with the defaults unless I answer.
4. Do milestone **M0** from `docs/05-build-plan.md`: create the layout from `docs/04-architecture.md`, move the handover documents into `docs/` and the content into `app/assets/content/`, pin package versions after reading each package's current page, and run the four spikes (speech, reminder, sound latency, motion frame times) on macOS and the iOS simulator.
5. Update the "Current state" section of `CLAUDE.md` with the Flutter version, pinned packages and spike results. Commit.
6. Report: what passed, what failed with the actual output, and what you verified by running it versus what you only wrote.

Then continue with M1 and M2. M2 is a vertical slice: Dictation only, built to the full standard in `docs/07-experience-and-motion.md`. Stop after M2 and wait for me to play it and approve the standard. Only then continue with M3, M4 and M5. After each milestone: run its acceptance checks, update `CLAUDE.md`, commit, and give me the same three-part report before starting the next.

Rules that matter most: all scoring and scheduling rules go in `packages/core` with unit tests; nothing copies a specific existing app's games, names or content; no network calls; durations and curves come only from the motion tokens; reduced motion always works; ask me before adding any dependency not listed in `docs/04-architecture.md`.
