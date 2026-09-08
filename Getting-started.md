# Getting started

## Requirements

For the Windows local AI narrator, install Git, Node.js, [uv](https://docs.astral.sh/uv/getting-started/installation/), and a current NVIDIA driver. The tested system has an RTX 4090 with 24 GB VRAM and 64 GB system RAM; this is a tested configuration, not a measured minimum requirement. Allow roughly 15–20 GB of disk space for models, the Python runtime, and caches.

No paid voice subscription, API key, or cloud speech account is required. Ollama is not used by this implementation.

## Install and launch

```powershell
git clone https://github.com/bobbyjayblack/llm-101.git
cd llm-101
.\start.bat
```

First setup creates an isolated Python environment, installs CUDA PyTorch and speech dependencies, downloads the pinned Qwen models and the word-alignment model, and generates three original synthetic narrator references. Allow several minutes for setup and additional time for the initial course audio preparation.

`start.bat` starts the audio service and web server, waits for readiness, and opens the default browser at **http://127.0.0.1:4173**. A background worker prepares missing Claire recordings and word timings. You can use the course while preparation continues. Use the audio icon immediately left of the settings cogwheel to see preparation progress in Reading & audio settings.

On later visits, double-click `start.bat`. Downloaded models, saved voices, recordings, and timings are reused. Starting again does not create duplicate launcher-managed services.

## Stop and resume

- **Stop in the player** stops the current reading.
- **Pause / Resume** holds and continues the audio position.
- **stop.bat** stops the background preparation worker and both services, releasing the audio model's GPU memory.

Completed recordings and timings survive stopping. The next start resumes missing preparation. These scripts manage only this project's processes; they leave Ollama and unrelated applications alone.

The web server uses `127.0.0.1:4173`; the Python audio service uses `127.0.0.1:4174`. Both bind to loopback. The launcher does not change your system-wide PowerShell execution policy.

## Update the course

Stop the services, pull the latest changes, and start again:

```powershell
.\stop.bat
git pull --ff-only origin main
.\start.bat
```

Refresh the browser after an update. Restarting loads the current server modules and narration inventory. Preserve any changes you made to tracked source files before pulling. Notes and progress live in browser storage; use **Download notes & progress** for a portable text copy. The app does not currently import that export.

## Work through a lesson

Lessons have bookmarkable local URLs such as `http://127.0.0.1:4173/?lesson=7`. Selecting a lesson or using Next/Previous changes the address and tab title. Back and Forward restore the corresponding lesson. Copy a lesson link or open it in a new tab from the sidebar. A valid URL overrides your last saved lesson; the base address resumes saved progress. The local course must be running for these bookmarks to work.

Scientific examples include equation cards with symbol definitions and a **Read equation** button. **Play lesson** reads the main teaching paragraphs; the equation button reads the detailed notation explanation. Below each lesson, **Course Overview So Far** is collapsed by default. Expand it to find course progress, weekly rhythm, **Download notes & progress**, scope, and references.

The header reads **LLM 101**. The arrow icon immediately to its left toggles the compact sidebar, with accessible Collapse sidebar / Expand sidebar labels. All 13 unit headings are listed; clicking one expands its lessons beneath it and keeps the other units in order below. Opening another unit collapses the previous list. Enter and Space operate unit buttons; Tab reaches the expanded lessons.

Expanding a unit scrolls the current lesson to the top without changing the selected lesson or saved passage. Select a lesson to open it. The numbered lesson title and reading status appear beneath the unit/lesson metadata. Next and Previous automatically expand the matching unit.

Expand a heading in **Course units** in the sidebar, then a lesson. Next and Previous also move across unit boundaries. Read or listen, inspect the lesson guide and readings, predict the lab result, run both scenarios, and compare your explanation with the quiz feedback and self-check criteria. Save useful results in your notes: lab controls and results reset when you change lessons. Lab traces are small deterministic teaching fixtures; expandable details expose the full structured output while narration reads a concise canonical summary. Changing a query or scenario stops active lab-result narration and clears stale highlighting.

**Mark lesson reviewed** saves your review date; it does not automatically grade your explanation or unlock another lesson. Use the recall prompts after three days and one week. The app does not record spoken recaps or send reminders; typing and operating-system dictation can populate the notes field.

## Browser voices without the local AI runtime

Node.js alone can serve the course:

```powershell
npm.cmd start
```

Open http://127.0.0.1:4173 and choose **Browser voices** in Reading & audio settings. Stop this foreground server with Ctrl+C in its terminal. Browser voices depend on your browser and operating system and may use network services.

Next: [Curriculum and labs](https://github.com/bobbyjayblack/llm-101/wiki/Curriculum-and-labs) and [Narration and word underlining](https://github.com/bobbyjayblack/llm-101/wiki/Narration-and-word-underlining).
