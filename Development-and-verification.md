# Development and verification

## Architecture

The frontend is plain HTML, CSS, and JavaScript, with no build step or Node runtime dependencies. `server.mjs` serves an explicit allowlist and proxies local audio requests. `audio_service.py` runs Qwen narration; `alignment.py` produces acoustic word timings. `service.ps1` manages both services and the resumable course-render worker.

| Files | Responsibility |
| --- | --- |
| `course.js` | Thirty lessons in thirteen units, lesson metadata, readings, recall, and training mathematics |
| `labs.js`, `labs.mjs` | Shared deterministic exercises, inspectable traces, and command-line runner |
| `app.js`, `narration.js` | Course interaction, playback, timing, and word ranges |
| `index.html`, `style.css` | Interface and themes |
| `server.mjs` | Local web server and audio proxy |
| `audio_service.py`, `voices.json` | Speech generation and narrator definitions |
| `alignment.py` | CPU word alignment and cached timing metadata |
| `audio-plan.js`, `prerender-audio.mjs` | Shared text inventory and background preparation |
| `setup-audio.ps1`, `requirements-audio.txt` | Isolated Python environment and model setup |
| `service.ps1`, `start.bat`, `stop.bat` | Startup, readiness, browser opening, and shutdown |

Read [AGENTS.md](https://github.com/bobbyjayblack/llm-101/blob/main/AGENTS.md) before contributing. Preserve loopback bindings, bounded generation requests, cache invalidation, learner storage, complete text alternatives, and ownership checks when stopping processes.

## Automated checks

From the project directory:

```powershell
npm.cmd ci
npm.cmd test
.venv\Scripts\python.exe -m unittest audio_service_test alignment_test
```

With both services running:

```powershell
.venv\Scripts\python.exe checks\audio-smoke.py
npm.cmd run test:browser
node checks/playback-latency.mjs
node checks/new-content-audio.mjs
```

The browser integration check requires Google Chrome and the Playwright development dependency. For the complete prepared Claire inventory:

```powershell
node checks/verify-prerender.mjs
node checks/verify-word-timings.mjs
```

Wait for background preparation to finish before the inventory checks. Test artifacts are written under `.service/` and are not committed.

`npm run test:browser` runs both the original real-playback checks and the full-curriculum navigation/lab suite. `checks/new-content-audio.mjs` separately checks actual unit-2 lesson and lab-instruction audio, timed word underlining, and pause/resume/stop; uncached clips can take time to synthesize. Read the preparation endpoint described in [Troubleshooting](https://github.com/bobbyjayblack/llm-101/wiki/Troubleshooting) to distinguish narrator readiness from a completed inventory.

## Documentation maintenance

The user command **release** authorizes reviewing pending changes, running appropriate checks, updating documentation, committing and pushing the application to `main`, and updating and pushing this wiki to `master`. Verify both remote commits before reporting completion. This convention is saved in AGENTS.md.

The interface release replaces the unit dropdown with expandable lesson lists, moves reading status into the lesson, places audio preparation in settings with a header shortcut, adds the compact-sidebar icon beside the LLM 101 title, and renders lesson guides plus inspectable lab inputs and traces. The current implementation passed 28 Node tests and both browser suites, covering navigation, keyboard controls, compact mode, scrolling, preparation cancellation, playback, notes, viewport overflow, lesson metadata/readings/recall, decoder traces, evidence notes, structured output, and cancellation of active lab narration on input changes.

The research-informed curriculum release also adds token/subword and embedding artifacts, a tensor-level causal decoder with raw and scaled attention, seeded top-k/top-p sampling, an independent full-rank capacity baseline alongside LoRA, objective and reward-hacking comparisons, retrieval provenance and snapshot eligibility, and adversarial citation/refusal/canary/rollback fixtures. These are deterministic offline teaching examples. Full JSON remains available in the UI details disclosure while lab narration uses a concise canonical summary.

README.md describes running and using the implemented course. COURSE-DESIGN.md separates current exercises from accessibility targets and future extensions. VERIFICATION.md records checks with their date and scope. The wiki is a separate Git repository at `https://github.com/bobbyjayblack/llm-101.wiki.git`, on `master`; the application repository uses `main`. Updating or pushing one does not update the other.

When changing lessons or labs, keep the curriculum page, learner instructions, and narration inventory descriptions consistent. Preserve the original indices for notes and bookmarks. Keep historical measurements labeled by their original inventory, and check local Markdown links and the published wiki pages after a documentation release.

## Current release verification

Verified on 2026-09-08 against the pending curriculum release:

- `node --check course.js`, `node --check labs.js`, and `node --check app.js` passed.
- `npm.cmd test` passed: 28 tests, 0 failures.
- `npm.cmd run test:browser` passed both browser suites, including real local playback, pause/resume/stop, highlighting, settings, fallback controls, all 30 lessons, 26 lab scenarios, quizzes, navigation, persistence, responsive layout, lesson guides, authored recall, decoder trace, evidence note, structured output, and stale lab-narration cancellation.
- Direct Node smoke calls covered both scenarios for units 4, 5, 7, 8, 9, 12, and 13. Documentation link and whitespace checks passed for the repository.
- The expanded lesson text invalidates stale narration through the content-plan hash. Full speech-model regeneration, complete acoustic review, Python speech checks, and a full expanded-course timing sweep were not rerun for this release; narrator readiness remains separate from completion of the current render plan.

The historical measurements below retain their original six-lesson scope.

## Recorded verification

The bookmark/equation release passed 20 Node tests and both browser suites. Coverage includes equation placement and read controls, complete audio-plan text coverage, direct lesson links overriding saved progress, fresh-context deep links, Back/Forward, reload, and invalid-number fallback. The collapsed overview was separately checked for default state, notes-export visibility, and keyboard operation. A real equation narration check verified word underlining and pause/resume/stop. Narrow-screen large-text controls now use a two-row header.

The following full-curriculum implementation results predate the added equations and URL navigation:

The full-curriculum update passed 19 Node tests and 9 Python tests. The browser suite checked all 30 lessons, both scenarios in each of 13 labs, quiz explanations, cross-unit navigation, original and new notes, review persistence, keyboard unit selection, 36 px light/24 px dark settings, and mobile overflow. Real local playback, pause/resume/stop, and word underlining were also checked. `checks/new-content-audio.mjs` exercises a new lesson and lab instruction with actual Qwen audio.

The expanded 815-clip plan is being prepared locally in the background. A complete acoustic/intelligibility sweep of the expanded course has not been performed. The following measurements belong to the **earlier six-lesson inventory**, not the full 30-lesson course:

- 10 Node tests and 9 Python tests passing.
- All 127 Claire clips served as valid cached WAVs.
- All 2,919 aligned words covered, ordered, and bounded within their recordings.
- Word-timing HTTP responses with a median of 16 ms and maximum of 32 ms.
- A real-browser audio startup measurement of 49 ms after timings were prepared.
- 224 browser observations across two audio segments with no mismatch between displayed words and saved timestamps, excluding samples within 45 ms of a boundary.
- Pause/resume, speed changes, practice underlining, stopping, and dark/light large-text checks.

These are measurements from that machine and test run, not guarantees for other hardware or browsers. Browser timing checks verify agreement with generated timestamps, not manually annotated phonetic accuracy. The latest style change removed the word background and text-color override; the underline uses `currentColor`.

See [VERIFICATION.md](https://github.com/bobbyjayblack/llm-101/blob/main/VERIFICATION.md) for detailed results and limitations, and [COURSE-DESIGN.md](https://github.com/bobbyjayblack/llm-101/blob/main/COURSE-DESIGN.md) for the roadmap.

## Licensing

Contributions to the original project material use the [LLM 101 Noncommercial License](https://github.com/bobbyjayblack/llm-101/blob/main/LICENSE.md). Models and dependencies retain their [third-party licenses](https://github.com/bobbyjayblack/llm-101/blob/main/THIRD-PARTY.md). Keep downloaded models, generated audio, Python environments, and private learner data out of Git.
