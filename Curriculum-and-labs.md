# Curriculum and labs

Mathematical examples include 28 equation cards across 22 lessons, placed beside their related explanations. Each card defines the notation in words and has a **Read equation** control using the selected narrator and word underlining. Examples include gradients, attention, perplexity, low-rank updates, cache memory, audio metrics, diffusion, and PSNR. Equation explanations are included in manual lesson preparation and the background audio plan. **Play lesson** continues to read the main teaching paragraphs; use the equation button for its detailed notation reading.

Each lesson has a bookmarkable URL, for example `http://127.0.0.1:4173/?lesson=7`. Selecting a lesson or using Next/Previous updates the address and browser tab title; Back and Forward restore the corresponding lesson. Sidebar lesson links support copying their address and opening a new tab. A valid lesson URL takes precedence over the saved lesson; opening the base address resumes your saved lesson. Invalid lesson numbers fall back to saved progress. These local links work on a computer running the course at that address.

The shared material below the lesson is grouped under **Course Overview So Far**, collapsed by default. Expand it for course progress, the weekly rhythm, **Download notes & progress**, course scope, and references.

The header is labeled **LLM 101**. Its leftmost arrow icon toggles the compact sidebar; the icon's tooltip and accessible label switch between Collapse sidebar and Expand sidebar.

All 13 **Course units** appear in the sidebar. Click a unit to expand its lessons directly underneath; the other unit headings remain in order below. Opening another unit collapses the previous list, and clicking an expanded unit collapses it. Select a lesson to open it. Expanding a unit scrolls the current lesson to the top without changing your reading position or notes. The numbered lesson title and reading status appear directly beneath the unit/lesson line. **Next lesson** and **Previous lesson** cross unit boundaries and expand the matching unit automatically. Unit buttons support Enter and Space; Tab reaches the expanded lessons. Original notes, answers, review dates, and passage bookmarks remain attached to the original six lessons.

| Unit | Lessons | Runnable lab |
| --- | --- | --- |
| 1. Orientation and the complete system | 1–6 | Trace evidence through a document assistant |
| 2. Mathematics and numerical computing | 7–8 | Dot product, finite-difference gradient, learning-rate failure |
| 3. Learning from data | 9–10 | Train a nonlinear network; diagnose a corrupted label |
| 4. Data sourcing and preparation | 11–12 | Group splits and cross-split duplicate detection |
| 5. Language modeling foundations | 13–14 | Train a count language model and inspect causal attention |
| 6. Training at scale | 15–16 | Batch/memory arithmetic and momentum checkpoint recovery |
| 7. Adaptation and post-training | 17–18 | Fit a low-rank update and inspect capacity limits |
| 8. Inference and serving | 19–20 | KV-cache memory and weight quantization |
| 9. Retrieval and application systems | 21–22 | Query evidence with a bounded workflow and hostile fixture |
| 10. Speech systems | 23–24 | Word error rate, waveform size, and stage latency budget |
| 11. Images, video, and multimodal systems | 25–26 | Motion alignment and ambiguous reconstruction |
| 12. Reliable production systems | 27–28 | Acceptance cases, tail latency, and stale-cache failure |
| 13. Capstone and oral defense | 29–30 | Query, narrate, evaluate, and defend an extractive assistant |

Each unit includes two lab scenarios, instructions, expected results, troubleshooting, and readable source. Predict before selecting **Run lab**; compare the result with the explanation and use the lesson's oral criteria to assess your understanding. Lab instructions, results, explanations, and recall prompts have read-aloud controls. Lesson guides expose prerequisites, suggested study time, readings, evidence tier, and a success check; the original six lessons retain authored recall prompts, notes, and bookmarks. Queries in units 9 and 13 use a small authored collection with lexical and deterministic fixed-vector ranking; unknown questions can return no evidence.

The research-informed labs are deterministic and inspectable. The language-modeling lab exposes token IDs, subword boundaries, unknown handling, embedding lookup, next-token targets, and a small learned comparison. Its decoder trace shows token-plus-position inputs, Q/K/V tensors, raw and `1/sqrt(d_k)` scaled scores, causal masking, attention, residual and normalization steps, MLP output, and logits. The adaptation lab compares LoRA with an independent full-rank closed-form capacity baseline, while the serving lab uses seeded top-k/top-p sampling and labels memory, throughput, and quality values as calculations or fixed proxies.

The retrieval lab compares lexical and fixed-vector rankings, reranks with evidence coverage, admits only eligible authored source snapshots, carries source version through answer, source spans, and cache traces, and uses freshness only as an equal-relevance tie-break. It includes a visible abstention path. Reliability fixtures cover prompt injection, malformed tools, unsupported citations, canary release, cache invalidation, and rollback. Lab results present concise canonical narration; expandable details retain the complete structured JSON trace. Editing a lab query or scenario clears the old result and stops active narration/highlighting.

The same exercises run from the repository without Python or a downloaded language model:

```powershell
node labs.mjs 3 0
node labs.mjs 3 1
node labs.mjs 13 0 Where do notes save?
```

Arguments are unit number (1–13), scenario (0 or 1), and an optional question used by units 9 and 13. Invalid units, scenarios, and questions longer than 500 characters are rejected. Edit `labs.js` to extend the examples, then run `npm test`. The speech latency inputs and large-model memory budgets are illustrative calculations, not measured performance. The nonlinear network and low-rank fitting exercises perform actual local optimization.

A study session can follow this sequence: read the lesson, predict and run both lab scenarios, check the quiz explanation, then explain the mechanism in the notes field using the self-check criteria. **Mark lesson reviewed** records your own review; it neither grades an oral answer nor unlocks another lesson. Return after three days and one week using the recall prompt. Labs reset when you change lessons; record results you want to retain in your notes.


## 1. Orientation and the complete system

- Lesson 1: The model and the system
- Lesson 2: Training versus inference
- Lesson 3: How language becomes an answer
- Lesson 4: Data and evaluation
- Lesson 5: Video super-resolution
- Lesson 6: Connect the pieces

Lab: **Trace a document assistant**. Predict which source can support a question about notes. Compare it with an unrelated question. Identify which components run and whether any weights change.

[Optional reference](https://arxiv.org/abs/2012.02181)

## 2. Mathematics and numerical computing

- Lesson 7: Vectors, tensors, and a Python refresher
- Lesson 8: Probability, loss, and gradients

Lab: **Check a gradient and a step**. Predict the dot product, derivative, new weight, and loss. Compare the finite difference with the analytic derivative, then explain the failed large step.

[Optional reference](https://www.deeplearningbook.org/contents/linear_algebra.html)

## 3. Learning from data

- Lesson 9: Train a small neural network
- Lesson 10: Generalization, baselines, and diagnosis

Lab: **Fit a nonlinear curve**. Train the four-hidden-unit network in both scenarios. Compare training error, held-out predictions, and the mean baseline. Save a diagnosis rather than only the final loss.

[Optional reference](https://www.deeplearningbook.org/contents/mlp.html)

## 4. Data sourcing and preparation

- Lesson 11: Build a documented dataset
- Lesson 12: Deduplication, leakage, and versioned evaluation

Lab: **Audit a split manifest**. Count shared source groups and duplicate texts across train and test. Propose a split that addresses both paths, and document any loss of coverage.

[Optional reference](https://arxiv.org/abs/1803.09010)

## 5. Language modeling foundations

- Lesson 13: Train a tiny language model
- Lesson 14: Attention and transformer architecture

Lab: **Learn counts and inspect attention**. Inspect token and embedding artifacts, fox transition counts, smoothed probabilities, a tiny learned probe, and the full causal decoder trace. Compare raw and scaled attention and verify that the causal mask gives future positions zero probability.

[Optional reference](https://arxiv.org/abs/1706.03762)

## 6. Training at scale

- Lesson 15: Batches, optimizers, and memory budgets
- Lesson 16: Distributed training and recoverable experiments

Lab: **Budget and resume training**. Calculate effective batch and parameter-state memory. Compare an uninterrupted momentum run with an interrupted and resumed run.

[Optional reference](https://www.deeplearningbook.org/contents/optimization.html)

## 7. Adaptation and post-training

- Lesson 17: Supervised adaptation and low-rank updates
- Lesson 18: Preferences, rewards, and distillation

Lab: **Learn a low-rank adaptation**. Fit a rank-one update while keeping the base matrix fixed. Compare its residual error and factor size with an independent full-rank fit, then inspect supervised and preference objective values plus the reward-hacking fixture.

[Optional reference](https://arxiv.org/abs/2106.09685)

## 8. Inference and serving

- Lesson 19: Decoding, context, and the KV cache
- Lesson 20: Quantization, batching, and serving tradeoffs

Lab: **Estimate cache memory and quantize weights**. Reconstruct the key-value memory formula, inspect a seeded sampling probe, and compare three serving configurations. Compare original and quantized weights and calculate reconstruction error; label estimates and fixed proxies clearly.

[Optional reference](https://arxiv.org/abs/2211.17192)

## 9. Retrieval and application systems

- Lesson 21: Retrieval, evidence, and grounded answers
- Lesson 22: Tools, agents, and failure recovery

Lab: **Retrieve evidence with a bounded workflow**. Ask about notes, training, or speech, then ask an unrelated or unsafe question. Compare lexical/vector/reranked sources, inspect evidence spans, source version eligibility and freshness, and verify coherent provenance, abstention, and bounded actions.

[Optional reference](https://arxiv.org/abs/2005.11401)

## 10. Speech systems

- Lesson 23: Audio representations and speech recognition
- Lesson 24: Speech synthesis and responsive voice interfaces

Lab: **Measure recognition and an audio budget**. Predict word error rate and the samples and bytes in the waveform. Add the illustrative stage durations and distinguish them from a real timing measurement.

[Optional reference](https://arxiv.org/abs/2006.11477)

## 11. Images, video, and multimodal systems

- Lesson 25: Autoencoders, GANs, and diffusion
- Lesson 26: Video restoration and multimodal evidence

Lab: **Align moving evidence before aggregation**. Read the arrays aloud, predict their average and error, and compare two different high-resolution candidates with the same degraded observation.

[Optional reference](https://arxiv.org/abs/2006.11239)

## 12. Reliable production systems

- Lesson 27: Evaluation that changes engineering decisions
- Lesson 28: Observability, caching, and controlled releases

Lab: **Run acceptance cases and invalidate a cache**. Inspect prompt-injection, malformed-tool, and unsupported-citation fixtures, compute the nearest-rank percentile, and trace canary, rollback, and source-cache invalidation decisions.

[Optional reference](https://arxiv.org/abs/1810.03993)

## 13. Capstone and oral defense

- Lesson 29: Build the inspectable teaching assistant
- Lesson 30: Oral defense, transfer, and maintenance

Lab: **Defend a working teaching assistant**. Run answerable, unanswerable, and adversarial queries. Use Read lab result, test interruption, inspect the full JSON trace, and write the architecture, evidence, evaluation, provenance, and rollback record. Track A fixed-vector/reranked retrieval is optional; Track B local generation remains future work.

[Optional reference](https://github.com/bobbyjayblack/llm-101/blob/main/VERIFICATION.md)
