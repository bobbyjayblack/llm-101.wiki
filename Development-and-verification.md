# Development and verification

## Architecture

The frontend is plain HTML, CSS, and JavaScript, with no build step or Node runtime dependencies. `server.mjs` serves an explicit allowlist and proxies local audio requests. `audio_service.py` runs Qwen narration; `alignment.py` produces acoustic word timings. `service.ps1` manages both services and the resumable course-render worker.

| Files | Responsibility |
| --- | --- |
| `course.js` | Thirty lessons in thirteen units and training mathematics |
| `labs.js`, `labs.mjs` | Shared local exercises and command-line runner |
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
```

The browser integration check requires Google Chrome and the Playwright development dependency. For the complete prepared Claire inventory:

```powershell
node checks/verify-prerender.mjs
node checks/verify-word-timings.mjs
```

Wait for background preparation to finish before the inventory checks. Test artifacts are written under `.service/` and are not committed.

## Recorded verification

The full-curriculum update passed 19 Node tests and 9 Python tests. The browser suite checked all 30 lessons, both scenarios in each of 13 labs, quiz explanations, cross-unit navigation, original and new notes, review persistence, keyboard unit selection, 36 px light/24 px dark settings, and mobile overflow. Real local playback, pause/resume/stop, and word underlining were also checked. `checks/new-content-audio.mjs` exercises a new lesson and lab instruction with actual Qwen audio.

The expanded 757-clip plan is being prepared locally in the background. A complete acoustic/intelligibility sweep of the expanded course has not been performed. The following measurements belong to the **earlier six-lesson inventory**, not the full 30-lesson course:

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
