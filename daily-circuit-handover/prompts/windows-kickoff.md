# Kickoff prompt: Windows laptop

Use this after the Mac has pushed milestones M0 to M5 to GitHub. Clone the repository on the Windows laptop, start Claude Code in it, and paste the text below.

---

You are doing the Windows pass of Daily Circuit. The app already runs on Mac and iPhone from this same repository.

1. Read `CLAUDE.md` (especially "Current state" and "Machines"), then `docs/02-product-spec.md`, `docs/04-architecture.md` sections 5, 6 and 10, `docs/07-experience-and-motion.md` (sections 9 and 11 matter most here), and `docs/05-build-plan.md` milestone M6.
2. Run `flutter --version` and `flutter doctor -v`. The Flutter version must match the one recorded in `CLAUDE.md`. Tell me about any mismatch or anything the doctor reports for Windows, and stop if a prerequisite is missing.
3. Create and switch to the branch `windows`.
4. Run `flutter pub get`, `flutter test`, then `flutter run -d windows`. Report the results as they are, including failures.
5. Run the Windows spikes if `CLAUDE.md` does not already hold their results: speak one word, play a sound on a tap and measure the delay, record frame times for the motion test screen in profile mode, and deliver a scheduled notification one minute ahead with the app closed. Find out from the current `flutter_local_notifications` documentation and from the test whether a Windows notification can repeat daily. Record the answer in `CLAUDE.md`.
6. Work through milestone **M6**: window minimum size and resizing, hover and focus states, keyboard hints and shortcuts in every event, the performance budgets on this laptop's own screen, number-pad keys in Sixty and Span, voice selection (a British English voice, and a clear message if none is installed), reminders using the approach the spike supports, and the export and import file dialogs.
7. Run the manual checklist in `docs/05-build-plan.md` and tell me which items you ran yourself and which need me at the keyboard.
8. Build a release (`flutter build windows --release`) and tell me where the output is.
9. Update "Current state" in `CLAUDE.md`, commit, push the `windows` branch and open a pull request.

Limits: change only what differs on Windows. Do not edit `ios/` or `macos/`. Do not change behaviour in `packages/core` unless a test proves a defect, and say so in the pull request. Ask me before adding a dependency.
