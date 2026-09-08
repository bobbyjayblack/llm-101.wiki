# Troubleshooting

## The course does not open

Run `start.bat` from a terminal so you can read its error message. Confirm Node.js and uv are installed. If startup succeeds but the browser does not open, visit http://127.0.0.1:4173 manually.

The services need ports 4173 and 4174. The launcher rejects conflicts rather than stopping unrelated programs. If you previously ran `npm start`, stop that foreground server with Ctrl+C before using the launcher.

## The local narrator is unavailable

Use **Check narrator status** in settings. Inspect `.service/audio-stderr.log` for audio errors and `.service/stderr.log` for web-server errors. CUDA narration requires a working NVIDIA GPU and driver. If GPU memory is exhausted, close other GPU-heavy applications and restart this project.

To repair missing dependencies, model files, or references:

```powershell
.\stop.bat
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\setup-audio.ps1
.\start.bat
```

Setup may need an internet connection to download missing files. Browser voices remain an optional fallback.

## New lessons or labs do not appear after updating

Stop the services, pull the current `main` branch, start again, and refresh the browser. Updating source files while the previous server is still running can leave its module allowlist or audio-plan status out of date. All 13 **Course units** are listed in the sidebar; expand a heading to see its lessons.

If a lab answer says no supporting evidence, try a question about notes, training, or speech in units 9 or 13. The assistant searches a small authored collection with lexical and deterministic fixed-vector ranking, evidence-coverage reranking, eligible source snapshots, and visible source spans. It abstains when evidence is insufficient and does not ask Ollama or an external model to answer arbitrary questions. Record useful results in the notes field before navigating away. Lab output is a concise narrated summary plus expandable full JSON details; changing the query or scenario stops active result narration and clears stale output.

## Interpreting deterministic lab traces

The new traces are teaching fixtures. Token IDs, subword boundaries, embedding lookup, decoder Q/K/V tensors, raw and scaled attention, causal masking, residuals, normalization, MLP output, logits, seeded top-k/top-p sampling, LoRA/full-rank fitting, retrieval provenance, and rollback decisions are intentionally small and inspectable. They demonstrate the mechanism without claiming to train or benchmark a production language model.

Serving memory and quality rows are calculations or fixed proxies, and the reliability fixtures are not a production security guarantee. Retrieval source versions must be eligible for the fixed snapshot; freshness breaks equal-relevance ties only. The selected source, evidence spans, answer, and cache trace retain one coherent provenance record.

## Reading starts slowly

Open Audio preparation using the audio icon left of the settings cogwheel and check preparation progress. Initial synthesis takes longer than replaying a saved clip. Let the background Claire preparation finish or use **Prepare lesson audio** for the selected narrator.

Preparation status is recorded in `.service/prerender-claire.json`; worker errors appear in `.service/prerender-stderr.log`. If the worker has exited with an error, run `start.bat` again to retry. Completed recordings are reused.

New text, a different voice, and dynamic experiment results can still require generation after the static course has been prepared.

**Local narrator is ready** means the speech service is available. It does not mean every course clip is already cached. With the web service running, check the current plan in PowerShell:

```powershell
Invoke-RestMethod http://127.0.0.1:4173/api/audio/preparation
```

`rendering` includes completed and total segments; `ready` means the worker finished that plan. `error` means inspect the worker log and retry startup. `not-started` means no progress record matches the current server's plan. Changed course content creates a new plan while reusing unchanged recordings. Run the full inventory verification scripts only after preparation is ready.

## Words are not underlined

1. Refresh the page after updating the app.
2. Select the local narrator and prepare the lesson audio to create missing timing files.
3. Use a browser with CSS Custom Highlight support. Browser voices additionally need word-boundary events from the selected voice.
4. Check `.service/audio-stderr.log` for alignment errors. If the alignment model is missing, repair setup using the commands above.

The underline intentionally disappears during longer pauses. A newly generated clip can start before alignment finishes; audio remains available while timings are prepared. The current style is an underline matching the text color, with no colored word background.

## Notes or progress appear missing

A URL containing `?lesson=N` intentionally opens that lesson instead of your previously saved lesson. Open the base address to resume the saved lesson. Invalid lesson numbers fall back to saved progress. The **Download notes & progress** button is inside **Course Overview So Far** below the lesson; expand that section to access it.

Notes and progress are stored in the browser/profile and origin where you used the course. Use the same browser and address consistently; `localhost` and `127.0.0.1` have separate browser storage. Clearing browser data removes saved notes and progress. Use **Download notes & progress** to keep a portable copy.

The course does not synchronize notes to an account or provide a cloud backup.

## Report a problem

Include the action that failed, the selected narrator and speed, whether the clip was already prepared, and relevant error messages. Do not include private notes or unrelated credentials in a public issue. [Open an issue](https://github.com/bobbyjayblack/llm-101/issues).
