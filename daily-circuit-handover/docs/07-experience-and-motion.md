# 07 Experience and motion

The owner's requirement: this must feel better and more advanced than Elevate, with animation throughout. This document sets that bar. It is as binding as the rules in `03-game-specs.md`.

## 1. The bar

- Every event feels like a small finished game, not a form with a submit button.
- Every answer produces an immediate physical response on screen, in sound and (iPhone) in the hand.
- Nothing stutters. See the budgets in section 9.
- Motion always explains something: what you touched, what happened, what comes next. No decoration that delays input.

## 2. Reference without copying

Nobody on the build may open Elevate to reproduce its screens, games, artwork, sounds or wording, and no screenshot or asset from it goes into the repository. The session that prepared this handover had no access to the owner's phone and did not view the app.

What is useful instead is the owner's own judgement. **Owner: fill this in before milestone 2** (`docs/owner-notes.md`, free text):

1. Which three moments in the apps you use feel best (a sound, a transition, a celebration)? Describe them in words.
2. What feels slow, childish or annoying?
3. How long should a celebration last before it gets in the way?
4. Sound on by default, or off?
5. Calm and precise, or loud and playful?

The builder turns those answers into requirements in words. Where an answer points at one specific app's trademark look, find a different way to give the same feeling.

## 3. Visual identity

Carried over from the prototype and original to this project: a **scoreboard and running-track** world.

- Large condensed numerals for streak, score and level, as on a stadium scoreboard.
- The day's events are numbered **lanes**.
- One accent colour, plus green for right and red for wrong. Right and wrong always carry a word or icon as well.
- Light and dark appearance, both designed, not inverted.

The builder may refine this, but must keep one coherent world across all events.

## 4. Motion system

Define these once as tokens in `app/lib/ui/motion.dart` and use nothing else.

| Token | Value | Use |
|---|---|---|
| `fast` | 120 ms | Press states, key taps |
| `base` | 200 ms | Most transitions |
| `slow` | 320 ms | Screen changes, panels |
| `hero` | 500 to 900 ms | One celebration per screen at most |
| `spring.snap` | stiff, no overshoot | Things locking into place |
| `spring.pop` | one small overshoot | Rewards, counters |
| `stagger` | 40 ms between siblings | Lists and lanes entering |

Rules:

1. Input is never blocked for longer than 300 ms. Any animation can be interrupted by the next tap or key.
2. One hero moment per screen. Everything else is quiet.
3. Elements move from where they were to where they are going; nothing appears from nowhere if it has an origin.
4. Numbers count, they do not swap.
5. **Reduced motion** (system setting, plus an in-app switch): replace movement, scale and shake with cross-fades of at most 150 ms. No information may depend on an animation having played.

## 5. Signature moments

| Moment | What happens |
|---|---|
| App open | Streak numeral settles, the three lanes slide in with `stagger`, the primary button is ready within 400 ms |
| Event intro | The lane expands to fill the screen; a short title card with the event's motif; 3-2-1 only for timed events |
| Right answer | The answer locks with `spring.snap`, a green wash spreads from the point of touch, a tick draws itself, a rising tone plays |
| Wrong answer | A two-cycle shake, red wash, then the correct answer moves into place while the wrong one steps aside |
| In-round run | Three right in a row lights a run marker; it grows with each further right answer and resets quietly on a miss |
| Round end | Score counts up, the level bar fills with `spring.pop`, a level gain gets the screen's hero moment |
| Day complete | The three lanes join into one closed loop (the circuit closes); the streak numeral flips to the new value like a scoreboard |
| Rest token used | Shown the next day as a calm, clear note on Today, never as a failure |

## 6. Each event's presentation

All original. If the owner finds any of these too close to a game they know from another app, change the presentation and keep the rule.

- **Dictation.** A waveform pulses while the word is spoken. Typed letters land on tiles on a baseline. On check the tiles turn over one by one; the first wrong tile stops the run and shakes, then the correct spelling assembles beneath, with the differing letters marked.
- **Gap.** The sentence has a physical slot. The four words are cards; a tap or drag flies the card into the slot. A right card locks with a click. A wrong card is pushed out and the right one slides in.
- **Either Or.** The sentence sits centre screen with one form at each side. Swipe, tap or arrow key; the chosen form travels into the gap. The rule rises from the bottom edge.
- **Trim.** Words sit on a line. Struck words dim. On check, correct cuts fall away and the sentence closes up; wrong cuts spring back.
- **Sixty.** A ring drains over the sixty seconds. Each solved sum flies up into a tally. The last ten seconds pulse once a second. No sudden ending: the ring closes, then the result.
- **Span.** Digits arrive on a split-flap display. Recall is typed onto the same flaps; a right string ripples green, a wrong one flips to show the true string.

Events and programmes specified in `09-raising-intelligence.md` and `10-ability-training.md` get their presentation designed when they are built, to this same bar. Programme sessions are longer and calmer than circuit events: less celebration, more focus, no countdown pressure outside timed drills.

## 7. Sound

- About ten short sounds: key tap, right, wrong, run step, tick, round end, level up, day complete, token used, button.
- **All original or public-domain.** Either synthesise them in a sound tool or use CC0 files, and keep a `SOUNDS.md` listing the origin and licence of each file. No sound taken from another app.
- Low-latency playback: the Flutter documentation's cookbook uses `flutter_soloud`, which lists iOS, macOS and Windows. Verify, then spike it in milestone 0.
- A sound setting with three states: on, quiet (right and wrong only), off. iPhone respects the silent switch.

## 8. Haptics (iPhone)

Light tap on key press in number pads, a firm single tap on right, a double on wrong, a longer pattern on day complete. Off with the system setting.

## 9. Performance budgets

Measured in profile mode with Flutter DevTools on the real devices, not in the simulator.

| Budget | Target |
|---|---|
| Frame time during any transition | Under 16.7 ms at 60 Hz; under 8.3 ms on a 120 Hz iPhone |
| Tap to visible response | Under 100 ms |
| Tap to sound | Under 60 ms |
| Cold start to usable Today | Under 2 seconds |
| Dropped frames in a full session | None visible; record a DevTools trace per platform at each milestone |

## 10. Tools

| Purpose | Tool | Status |
|---|---|---|
| Most motion | Flutter's own animation framework, implicit animations, `CustomPainter` | Built in |
| Declarative chains and staggering | `flutter_animate` (4.5.2 seen; lists Windows, macOS, iOS) | Verify, then pin |
| Authored interactive animation | `rive` (0.14.x seen; its docs list iOS, macOS, Windows) | Optional. Only if someone authors original Rive files |
| Colour washes and transitions | Fragment shaders | Optional. Spike on Windows first |
| Renderer | Impeller, the default on iOS and, from Flutter 3.47, on macOS and Windows | Use the default; record any opt-out in `CLAUDE.md` |

## 11. Desktop

- Hover and pressed states on every control; pointer cursor on anything clickable.
- A visible keyboard hint beside each action (1 to 4, arrows, Enter).
- Layout animates on window resize without jumping; minimum window 420 by 640.
- Most Windows laptops run at 60 Hz: test there, not only on the Mac.

## 12. Quality gate

Before building all six events, build **one** to this standard end to end (Dictation, with intro, feedback, run marker, round end, sound and haptics) and give it to the owner. Only after the owner says it meets the bar do the other five follow, reusing its parts.
