# University LLM course research

The LLM 101 research collection compares university courses that teach language models, their professors, syllabi, books, and public student feedback. The research date is 2026-09-07. It contains six primary offerings and five dated comparison offerings, for 11 class dossiers, plus 12 book dossiers.

## What the catalog covers

The primary set includes Stanford CS336 (Language Modeling from Scratch), Stanford CS224N (NLP with Deep Learning), UC Berkeley CS 194/294-267 (Understanding LLMs: Foundations and Safety), CMU 10-423/10-623 (Generative AI), Princeton COS 597R (Deep Dive into Large Language Models), and MIT 24.S90/24.S96 (Demystifying Large Language Models). The additional dossiers cover Stanford CS25, CMU 11-697, CMU 17-630, Princeton COS 597G, and MIT 6.S915.

Each class dossier records the professor or staff, course number, offering, official syllabus or schedule, book status, student-course feedback, instructor-review evidence, and limits on what public sources can establish. “No reliable review found” is preserved where appropriate. Public comments are self-selected and cannot estimate overall satisfaction or teaching quality; instructor-rating pages are separated when they refer to another course or term.

## Books and chapter evidence

The 12 book dossiers cover every title explicitly listed as required, useful, recommended, or optional in the primary offerings, plus one closely related unassigned Goldberg publication. Each dossier documents its official table of contents and reviews chapters against LLM 101’s lessons. Access is labeled explicitly:

- Full-text review: the reviewer could inspect the author-hosted text, such as Jurafsky and Martin’s open draft, Eisenstein’s author draft, the exact 2015 Goldberg *Primer*, Goodfellow et al.’s *Deep Learning*, and Nielsen’s online book.
- Preview/companion review: chapter assessment uses publisher previews, companion notebooks, or other limited material, such as *Natural Language Processing with PyTorch* and *Natural Language Processing with Transformers*.
- TOC/abstract review: only the official contents, abstract, or limited preview was available, as with Charniak and the MIT optional supplements.

These tiers describe evidence access, not a quality ranking. Editions are kept separate: the CS224N-linked Goldberg *Primer* is a 2015 manuscript, distinct from Goldberg’s 2017 *Neural Network Methods for Natural Language Processing*; the Jurafsky and Martin dossier is the August 20, 2024 third-edition draft rather than the reorganized current release.

The complete catalog, class files, book files, sources, and evidence audit remain in the [main repository research directory](https://github.com/bobbyjayblack/llm-101/tree/main/research/university-llm-courses). The [LLM 101 recommendations](https://github.com/bobbyjayblack/llm-101/blob/main/research/university-llm-courses/LLM-101-RECOMMENDATIONS.md) map the research to the implemented lessons and labs.

## How the research shaped the course

The released course keeps its beginner-facing sequence while adding inspectable bridges between model mechanics, evidence-grounded applications, and production decisions. Lesson guides now expose prerequisites, suggested study time, readings, evidence tier, and success checks. The first six lesson indices remain stable for existing localStorage notes and bookmarks, and authored recall prompts remain separate from self-reviewed progress.

The implemented labs use offline deterministic fixtures: token IDs and subwords, embedding lookup, scaled causal attention with Q/K/V and mask traces, seeded top-k/top-p sampling, LoRA versus an independent full-rank capacity baseline, preference and reward-hacking comparisons, serving calculations, retrieval ranking and provenance, abstention, adversarial citations, canary release, cache invalidation, and rollback. The required capstone remains a bounded extractive assistant. Optional Track A adds fixed-vector/reranked retrieval; Track B, a local generative adapter or conversational tutor, remains future work.

## Limits and verification

The research record is a bounded public-source sample. Some syllabi are paper seminars, some books are optional, and some course materials may be private or LMS-only. Student feedback is not a controlled evaluation. The course implementation similarly labels toy calculations, fixed proxies, and authored safety fixtures accurately; they do not represent production benchmarks or broad security and fairness guarantees.

The current curriculum release passed 28 Node tests and both browser suites. The browser checks covered real local playback, pause/resume/stop, highlighting, settings, fallback controls, all 30 lessons, 26 lab scenarios, quizzes, navigation, persistence, responsive layout, lesson guides, authored recall, decoder traces, evidence notes, structured output, and stale lab-narration cancellation. Full speech-model regeneration, complete acoustic review, Python speech checks, and a full expanded-course timing sweep were not rerun for this release. See [Development and verification](https://github.com/bobbyjayblack/llm-101/wiki/Development-and-verification) and the [main VERIFICATION.md](https://github.com/bobbyjayblack/llm-101/blob/main/VERIFICATION.md) for scope and historical measurements.
