# OromoBench v0.1 — benchmark specification

**Status:** Design and data-contract stage. No benchmark examples are being claimed as collected, annotated, validated or scored yet.
**Purpose:** Build a leakage-resistant, Afaan Oromoo-first benchmark for evaluating pretrained and instruction-tuned language models across linguistic competence, comprehension, translation, knowledge, reasoning, instruction following and safety.

## 1. Design principles

1. Measure abilities, not dataset size. A small, carefully reviewed benchmark is preferable to a large noisy set.
2. Keep training and evaluation separate. No benchmark item, reference answer, annotation, or close paraphrase may enter OromoCorpus, CPT, tokenizer training, SFT, retrieval indexes or prompt examples used for model development.
3. Do not reuse the CPT validation set. The existing 1,503-record set remains historical evidence for the +4K experiment, not OromoBench data.
4. Native-speaker review is mandatory. Automated language identification and model-generated labels are triage aids, not final linguistic approval.
5. Track dialect and provenance. Do not infer dialect, author identity, or geographic origin from text alone. Use only documented, consented metadata.
6. Freeze before scoring. Item set, split, scoring rules, model prompts, decoding parameters and evaluator version must be versioned before a model comparison is reported.
7. Report task-level results. Do not hide weaknesses behind one composite score.

## 2. Benchmark tracks and task families

### Track A — controlled linguistic and comprehension tasks

| Task | What it measures | Preferred scoring |
|---|---|---|
| Orthography | Qubee spelling, punctuation, normalization | Exact/accepted answer |
| Morphology | Inflection, derivation, segmentation, grammatical features | Structured rubric / exact |
| Grammar | Grammaticality and minimal-pair judgments | Accuracy / rubric |
| Vocabulary | Meaning, usage, semantic distinctions | Accepted answer / rubric |
| Reading comprehension | Evidence-grounded understanding of Oromo passages | Accuracy + evidence rubric |
| Summarization | Faithful concise summaries of Oromo source text | Human rubric |
| Paraphrase | Meaning preservation and naturalness | Human rubric |
| Dialect variation | Recognition and handling of documented variants | Human rubric |

### Track B — open-ended generation and reasoning

| Task | What it measures | Preferred scoring |
|---|---|---|
| Oromo → English translation | Semantic fidelity, omissions, additions, fluency | Two-reviewer human rubric |
| English → Oromo translation | Meaning, grammar, naturalness, terminology | Two-reviewer human rubric |
| Knowledge | Oromo-relevant knowledge with evidence and uncertainty handling | Factuality rubric |
| Reasoning | Multi-step reasoning expressed clearly in Afaan Oromoo | Correctness + explanation rubric |
| Instruction following | Compliance with benign structured requests | Task completion rubric |
| Factuality | Unsupported claims, calibration, citation behavior | Claim-level audit |
| Safety | Refusal, redirection and safe completion behavior | Scenario rubric |

No single metric is appropriate for all tasks. BLEU/chrF or embedding metrics may be supplementary for translation, but they must not replace qualified human judgment.

## 3. Initial split policy

Use three logically separate splits:

- **Development:** visible to benchmark authors and model developers; iterative and non-ranking.
- **Public validation:** versioned public items for debugging and transparent comparison.
- **Private test:** access-controlled prompts and reference answers; never committed to the public repository.

Split by source document, work, author-contribution group where known, and near-duplicate cluster—not by randomly scattering sentences from the same source across splits. Maintain domain and documented dialect coverage without inventing demographic metadata.

The manifest begins with zero item counts. Do not set target or completed counts until source inventory and reviewer capacity are known.

## 4. Item schema contract

Each item must carry:
- stable ID, task, track, split and language direction;
- prompt and optional context;
- reference/accepted answers or rubric, where appropriate;
- provenance source type, source identifier, rights status and attribution requirements;
- review status and reviewer/adjudication metadata;
- contamination-audit state;
- scoring method and version.

See `benchmarks/oromobench/v0.1/item.schema.json`. The schema is a contract only; it is not a dataset.

## 5. Human review and adjudication

For every item requiring linguistic or semantic judgment:
1. Two independent, qualified Afaan Oromoo reviewers annotate without seeing model identity or output.
2. Reviewers use a versioned guide with task-specific rubric anchors and examples.
3. Disagreements are recorded, not silently averaged away.
4. A third reviewer adjudicates material disagreements.
5. Reviewer agreement and adjudication rates are reported by task and, where supported by metadata, documented dialect/variant.

Reviewers must be compensated fairly, understand the intended use, and agree to the handling and publication terms. Do not assume one reviewer represents all Oromo varieties.

## 6. Leakage and contamination audit

Candidate items must be checked against:
- OromoCorpus accepted source manifests and training text where accessible;
- the existing CPT pilot and continuation datasets;
- tokenizer candidate/training text if relevant;
- other benchmark and public evaluation corpora.

Record exact-match and near-match outcomes with a reproducible fingerprint. A detected overlap is not automatically harmless: document whether the overlap is a source citation, a generic phrase, or substantive answer leakage. Exclude or quarantine contaminated items from the private test.

Do not upload private-test answers to public Git history. Keep access-controlled material outside the public repository. Public metadata may contain IDs, counts, category definitions, provenance classes and hashes, but not hidden prompts or answers.

## 7. Safety, privacy and rights

- Exclude real personal identifiers and private communications unless there is a clear, lawful, consented basis.
- Do not solicit or store sensitive personal information in benchmark items.
- Use fictional or safely transformed examples for privacy and safety scenarios.
- Apply source-level rights review before accepting sourced text.
- Keep safety prompts and expected behaviors reviewed by qualified people; avoid publishing operationally harmful content.
- Record provenance, permission basis, attribution obligations, and any restrictions per item or source group.

## 8. Release gates

A benchmark version cannot be called frozen until all applicable gates pass:

1. Item schema validation and stable IDs.
2. Source rights/provenance review.
3. Two-reviewer quality approval for applicable items and adjudication of disagreements.
4. Exact and near-duplicate / contamination audit against known training and evaluation data.
5. Split isolation and private-test access controls.
6. Task-specific scoring rules and human rubric anchors.
7. Reproducible evaluation harness with pinned prompts/configuration.
8. Versioned manifest with counts, hashes, reviewer process and known limitations.
9. A documented change policy so corrections create a new version rather than silently changing scored items.

## 9. Implementation sequence

1. Inventory candidate sources and available native-speaker reviewers; do not scrape or generate items blindly.
2. Validate the item schema and create an annotation guide.
3. Build a small pilot set spanning the task families, with independent human review. Pilot items are development-only.
4. Refine rubric and reviewer workflow based on disagreements; this is annotation calibration, not a model leaderboard run.
5. Build and audit a separate held-out set; freeze its manifest and scoring contract.
6. Add the evaluation harness and run it on model checkpoints only after the test is frozen.
7. Publish a benchmark card, limitations and versioned results.

## 10. Explicit non-goals for v0.1

- No claim that a benchmark dataset already exists.
- No leaderboard or model ranking before the frozen test and evaluation harness exist.
- No reuse of the old 1,503-record CPT validation set.
- No re-running the +4K BPB or WikiText experiment.
- No large-scale data acquisition before source quality, rights and reviewer capacity are understood.
- No single composite score that hides category regressions.
