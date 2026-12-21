# Oromo AI Roadmap

## Project objective

Oromo AI is building an open, research-grade Afaan Oromoo AI stack with a deliberate progression from validated data to language modeling, instruction tuning, evaluation, and applications.

Canonical component names used throughout this roadmap are **OromoCorpus** for the corpus family, **OromoTokenizer** for tokenizer research, **OromoLM** for the model family, and **OromoBench** for evaluation. See `docs/NAMING.md`.

The working sequence is:

```text
OromoCorpus
  ↓
OromoTokenizer research                 ✅
  ↓
Controlled native-vs-augmented CPT     ✅ first pilot
  ↓
Exact normalized LM evaluation         ✅
  ↓
Longer +8K CPT / forgetting controls   ✅ v0.3 complete
  ↓
+4K controlled model-level ablation    ✅ gate complete; strongest current candidate
  ↓
Tokenizer/model Pareto decision
  ↓
Scale experiments
  ↓
Instruction tuning
  ↓
OromoBench
  ↓
Inference/API/applications
```

The project should not skip ahead simply because later stages are more visible.

The active OromoCorpus objective is **50 million net unique OromoLM-tokenizer tokens minimum**, with **100 million tokens preferred**. Counts are taken after cleaning and cross-source deduplication; evaluation holdouts and separately labeled synthetic data do not count toward this natural-language target.

---

## Phase 0 — Repository and research foundation

**Status: complete**

Completed:

- repository structure;
- Python/uv environment;
- testing framework;
- project-level data directories;
- model/training/evaluation scaffolding.

---

## Phase 1 — Corpus ingestion and provenance

**Status: complete for initial production source**

Completed:

- AfriBERTa Oromo source ingestion;
- stable source identifiers;
- record schema;
- provenance metadata;
- source licensing documentation;
- raw/processed separation.

Initial source:

```text
castorini/afriberta-corpus
subset: afaanoromoo
license: Apache-2.0
```

---

## Phase 2 — Conservative cleaning and production corpus

**Status: complete for v0.1.2**

Current production corpus:

```text
afriberta_oromo_v0.1.2
```

Validated output:

```text
410,193 processed records
52,122,367 processed characters
614 primary quality rejections
34 duplicate-after-cleaning records
648 rejection-ledger entries
```

Processed SHA-256:

```text
6f990088c8fb319b46c9a25a1c463e7a700cc8d292da781cfcc44ac4391ee0f6
```

The cleaning philosophy remains conservative: remove demonstrable extraction/data noise without flattening dialect, orthography, politics, religion, style, or legitimate multilingual context.

---

## Phase 2B — OromoCorpus expansion

**Status: 50M minimum achieved; expansion toward 100M active**

Release milestones:

| Release | Net unique OromoLM tokens | Release requirement |
| --- | ---: | --- |
| OromoCorpus v0.2 | **50M minimum** | Multiple licensed source families, cross-source deduplication, and published mixture statistics |
| OromoCorpus v0.3 | **100M preferred** | Broader domain and dialect balance with reproducible source manifests |

The official total is calculated only after conservative cleaning and exact/near-duplicate removal across all included sources. The project will additionally report raw records, characters, whitespace tokens, and per-source retention so that the expansion remains auditable.

### Verified expansion progress — 2026-10-17

Using the Oromo Unigram 48K + byte-fallback research tokenizer as the current planning reference:

| Accepted source | Net-new records | 48K reference tokens | Status |
| --- | ---: | ---: | --- |
| AfriBERTa Afaan Oromoo v0.1.2 | 410,193 | 9,587,934 | approved seed |
| Wikimedia omwiki v0.1 | 2,254 | 1,070,896 | approved/frozen |
| VOA Afaan Oromoo via WURA v0.1 | 9,510 | 1,899,811 | approved/frozen |
| WaxalNLP Oromo ASR v0.1 | 44,194 | 1,934,045 | approved/frozen |
| MADLAD-400 Oromo v0.2 | 18,704 | 17,873,390 | approved/frozen — ODC-BY |
| HPLT 3.0 gaz_Latn v0.1 | 26,655 | 19,771,727 | approved/frozen — CC0 packaging; underlying text caveat |
| Michsethowusu Oromo Sentiments cleaned subset v0.1 | 193,681 | 3,877,136 | approved/frozen |
| Michsethowusu English–Oromo monolingual subset v0.1 | 45,048 | 1,185,406 | approved/frozen |
| Glot500 Oromo source-partitioned subset v0.1 | 80,069 | 5,913,656 | approved/frozen |
| FineWeb2 `gaz_Latn` v0.1 | 22,205 | 11,706,955 | approved/frozen — ODC-By 1.0; underlying text caveat |
| GlotCC V1 `gaz-Latn` | 2,109 | 1,716,558 | approved/frozen — CC0 packaging; underlying text caveat |
| AllenAI NLLB `gaz_Latn` v0.1 | 1,101,371 | 16,701,572 | approved/frozen — ODC-By 1.0; source-specific terms apply |
| mOSCAR V2 `gaz_Latn` | 12,215 | 820,958 | approved/frozen — CC-BY-4.0 dataset terms |
| Mozilla Common Voice Oromo 27.0 | 18,367 | 170,146 | approved/frozen — CC0-1.0; validated text only |
| **Accepted total** | **1,986,575** | **94,230,190** | **188.46% of v0.2 minimum / 94.23% of 100M target** |

### BSSCO Oromia legal corpus — extraction feasibility validated

The BSSCO government legal repository is now an active high-value candidate source. Inventory validation found **291 live PDFs / 2,176.06 MiB**. A 30-file stratified audit showed a hybrid corpus: **40% directly text-rich**, **50% scan-heavy/very-low direct text**, and **10% with no direct text**. OCR experiments recovered clean Afaan Oromoo from scan-only pages when page orientation and Oromo regions were handled explicitly.

The source is often trilingual (Afaan Oromoo / Amharic / English), and a single large PDF was shown to contain Oromo, English, and Amharic pages with changing orientation. The next milestone is therefore a reusable **page-level language/orientation router** followed by a full 30-file Oromo-yield audit.

**Important:** BSSCO remains **candidate-stage** and adds **0 accepted tokens** until rights review, extraction, filtering, cross-source deduplication, reference-token measurement, and freezing are complete. See `docs/sources/BSSCO_OROMIA_LEGAL_AUDIT.md`.

## FineWeb2 approval and 74.82M milestone

FineWeb2 `gaz_Latn` v0.1 is approved/frozen after full-partition exact cross-source deduplication, canonical 5-word-shingle Jaccard near deduplication at 0.85, and a narrow evidence-based quality pass. The accepted artifact contributes **22,205 records / 11,706,955 48K-reference tokens**, taking OromoCorpus to **74,820,956 tokens (74.82% of the preferred 100M target)** with **25,179,044 tokens remaining**. Dataset packaging is recorded as ODC-By 1.0; underlying individual Common Crawl content rights are not independently verified.

See `docs/sources/FINEWEB2_OROMO_REPORT.md`.

### GlotCC, NLLB, and mOSCAR approvals — 94.06M milestone

GlotCC V1 `gaz-Latn` contributes **2,109 records / 1,716,558 reference tokens** after exact cross-source deduplication, canonical near deduplication, and a narrow structural-quality pass.

AllenAI NLLB `gaz_Latn` contributes **1,101,371 records / 16,701,572 reference tokens** after global Oromo-side consolidation across 45 non-empty pair configs, conservative quality filtering, sentence-aware exact containment against the accepted corpus, similarity-normalized deduplication, and canonical 5-word-shingle Jaccard near deduplication.

mOSCAR V2 `gaz_Latn` contributes **12,215 native text segments / 820,958 reference tokens** after native-segment extraction, exact cross-source deduplication, a narrow English/Ethiopic/very-short quality filter, and canonical near deduplication against whole-record and sentence-span units.

Together these three promotions move the authoritative OromoCorpus planning baseline to **1,968,208 records / 94,060,044 reference tokens (94.06% of 100M)**, leaving **5,939,956 tokens**.


### MADLAD-400 approval

MADLAD-400 Oromo v0.2 is accepted under the upstream AllenAI MADLAD-400
dataset's published **ODC-BY** license. The project preserves AllenAI /
MADLAD-400 attribution and explicitly records that the approval relies on the
dataset-level license representation rather than independent clearance of
every underlying Common Crawl content item.

The approved artifact contributes **18,704 records / 17,873,390 48K-reference
tokens**. Provenance recovery independently mapped **1,917 records / 1,874,398
tokens (10.49%)** to official v1.5 URLs and timestamps across 182 domains; the
remaining source-level provenance is not independently verified, but this no
longer blocks project acceptance under the upstream dataset license.

See `docs/sources/MADLAD_400_LICENSE_DECISION.md`.

### HPLT 3.0 approval and 50M milestone

HPLT 3.0 `gaz_Latn` v0.1 contributes **26,655 records / 19,771,727
48K-reference tokens** after restricting the release to WDS bins 8–10,
cross-source exact/near deduplication, structural-quality screening, and a
full GlotLID v3 pass over the structurally clean candidate population.

The frozen artifact contains 26,570 `gaz_Latn` top-1 records and 85
`hae_Latn` top-1 records across 1,091 unique domains. Ambiguous,
strong-non-Oromo, structurally flagged, and WDS 5–7 material remain excluded
from v0.1.

HPLT licenses the dataset packaging under CC0 while stating that it does not
own the underlying extracted text. The project therefore records underlying
individual-content rights as not independently verified. See
`docs/sources/HPLT3_LICENSE_DECISION.md`.

```text
50M minimum achieved: 52,137,803 reference tokens
margin above 50M:       2,137,803 reference tokens
progress to 100M:       52.14%
```

The full WURA Oromo package remains under review and does not count toward the accepted total. WURA is currently used as a source-discovery/provenance layer; only independently rights-cleared subsets enter OromoCorpus.

MADLAD-400 Oromo completed exact deduplication, canonical near deduplication,
conservative quality triage, GlotLID-assisted language review, manual review,
48K-reference measurement, and provenance investigation before its v0.2
approval.

The frozen research-clean artifact contains **18,704 records / 17,873,390
reference tokens** and is now included in accepted OromoCorpus under the
upstream MADLAD-400 **ODC-BY** dataset license. Official v1.5 recovery covers
1,917 records across 182 domains; the remaining source-level provenance is
documented as not independently verified rather than omitted from the audit
trail.

With the 50M minimum achieved, the next-source strategy prioritizes progress toward 100M and corpus balance. New sources should materially improve domain, dialect, literary, educational, technical, public-information, or conversational coverage; raw size alone is no longer the primary constraint.

Primary work:

- maintain a source registry containing ownership, license, provenance, acquisition date, domain, dialect metadata, and redistribution constraints;
- audit and ingest additional public or explicitly licensed Oromo sources;
- perform source-specific native-speaker quality sampling;
- deduplicate at document, paragraph, and near-duplicate levels across sources;
- balance education, literature, news, public documents, technical material, cultural material, and conversational language;
- isolate OromoBench and other evaluation material before any training export;
- keep synthetic and machine-translated datasets versioned separately from the natural-language corpus.

The first expansion audit should measure the net contribution of each candidate source against `afriberta_oromo_v0.1.2`; raw advertised source size is not treated as usable yield.

Detailed plan: `docs/CORPUS_EXPANSION_PLAN.md`

---

## Phase 3 — OromoTokenizer research

**Status: baseline and custom-candidate experiments complete**

Completed:

- reusable tokenizer metric layer;
- deterministic benchmark harness;
- frozen 10,000-record evaluation holdout;
- alignment audit;
- unknown-token audit;
- established multilingual baselines;
- custom SentencePiece Unigram candidates;
- 16K/24K/32K/48K vocabulary sweep;
- 32K and 48K byte-fallback variants;
- leakage-safe 400,193-record tokenizer training corpus.

Frozen tokenizer evaluation sample:

```text
10,000 records
seed: 20260919
SHA-256:
369c4438beab0d619336448eab7e27aae29d0722fd089088dbf0b2addc3d81f5
```

Serious OromoTokenizer research references:

```text
oromo-unigram-32k-byte
oromo-unigram-48k-byte
```

Current strongest sequence-efficiency reference:

```text
oromo-unigram-48k-byte
1.4000 tokens/word
38.75% word fragmentation
61.25% single-token words
0 unknown tokens
```

These are **OromoTokenizer research candidates**, not a final production tokenizer.

Detailed report:

`docs/TOKENIZER_RESEARCH_REPORT.md`

---

## Phase 4 — Causal-LM tokenizer and base-model research

**Status: core tokenizer strategy experiments complete; Gemma +8K and +4K are under controlled model-level comparison**

### Phase 4A — native causal tokenizer benchmark

Completed on the frozen 10K Oromo holdout:

| Native tokenizer | Tok/Word | Frag % | Single % | UNK |
| --- | ---: | ---: | ---: | ---: |
| Gemma 3 1B | **2.7855** | **85.91%** | **14.09%** | 0 |
| Qwen3.5 0.8B | 2.9191 | 86.94% | 13.06% | 0 |
| Llama 3.2 1B | 3.0311 | 88.32% | 11.68% | 0 |
| Qwen3 0.6B | 3.0713 | 88.89% | 11.11% | 0 |
| Mistral 7B v0.3 | 3.3241 | 93.09% | 6.91% | 0 |

Gemma 3 currently has the most efficient native causal tokenizer of the tested families, but every native tokenizer remains substantially less sequence-efficient than the custom Oromo references.

### Phase 4B1 — whole-word vocabulary augmentation

Completed for:

- Llama 3.2 1B;
- Qwen3 0.6B;
- Gemma 3 1B.

Candidate words are derived only from the 400,193-record leakage-safe tokenizer-training split and ranked by:

```text
frequency × (native token pieces - 1)
```

Results:

| Model tokenizer | Native | +2K | +4K | +8K | +16K |
| --- | ---: | ---: | ---: | ---: | ---: |
| Llama 3.2 1B | 3.0311 | 2.5705 | 2.4715 | 2.3716 | **2.2821** |
| Qwen3 0.6B | 3.0713 | 2.6063 | 2.5058 | 2.4049 | **2.3140** |
| Gemma 3 1B | 2.7855 | 2.4475 | 2.3692 | 2.2903 | **2.2172** |

The largest early gain occurs in the first few thousand additions. At +4K, all three tokenizers reach approximately 38% word fragmentation, close to the custom Oromo 48K reference. Token-per-word efficiency, however, remains well above the custom reference of 1.4000.

### Current decision state

Phase 4 has now progressed beyond tokenizer-only feasibility:

- native causal tokenizers cover Oromo but tokenize it inefficiently;
- whole-word augmentation materially improves Oromo sequence efficiency while preserving native token IDs;
- the generic internal-subword `AddedToken(single_word=False)` experiment was rejected because it increased total token count;
- the cleaned Gemma +8K whole-word candidate was frozen as a model-level training candidate;
- the +8K tokenizer reduces the frozen 10K holdout from 2.7855 to 2.2907 tokens/word, a 17.77% reduction;
- deterministic scaled native-subtoken-centroid initialization was selected for the 8,000 new embeddings;
- a controlled native-vs-+8K CPT pilot has now been completed.

The first model-level evidence showed that +8K reduces the same-text training workload by 15.70% and measured A100 training wall time by 18.12%, with only a small VRAM increase. That pilot's reconstructed ~6.23% quality estimate is now historical: exact v0.2 BPB measured a 7.47% +8K deficit, and the later v0.3 fresh-data continuation reduced that deficit to only ~0.057% while passing the frozen WikiText retention gate.

Detailed evidence is frozen in `docs/CPT_PILOT_REPORT.md`,
`docs/CPT_RERUN_V0_2_RESULTS.md`, and
`docs/CPT_LEARNING_CURVE_V0_3_RESULTS.md`.

The base model/tokenizer strategy therefore remains evidence-gated rather than
final. Gemma +8K is retained as a validated efficiency-oriented candidate. The
+4K model-level ablation has now completed both predeclared training stages; its
Stage A exact Oromo BPB was 1.844463004 versus 1.863338883 for +8K at the
pilot-equivalent point. Final selection waits for the +4K Stage B exact Oromo
BPB curve and WikiText retention check.

---

## Phase 4C — +8K fresh-data continuation v0.3

**Status: complete**

The Gemma +8K path was continued from the preserved v0.2 checkpoint on a fresh,
deterministic six-source Oromo continuation set:

```text
records:          146,038
whitespace words: 10,039,123
+8K tokens+EOS:   24,078,782
packed sequences: 23,515
optimizer steps:  1,470
pilot train/validation exact-text overlap: 0
```

Exact Oromo BPB learning curve:

| Step | BPB |
| ---: | ---: |
| 250 | 1.799051259 |
| 500 | 1.758329918 |
| 750 | 1.741555246 |
| 1,000 | 1.735902233 |
| 1,250 | 1.734835917 |
| 1,470 | **1.734823064** |

The native-tokenizer CPT reference remains **1.733832395 BPB**, leaving the
final +8K checkpoint about **0.057% higher/worse**. The quality gate was
therefore not crossed, although the earlier ~7.47% gap was almost entirely
closed.

The frozen WikiText retention gate also passed:

```text
untouched Gemma WikiText BPB: 1.013254631
predeclared +5% ceiling:      1.063917363
final +8K WikiText BPB:       1.033754855  PASS
```

The A100 run was copied back to the local research environment and 53 hashed
files matched the RunPod-generated SHA-256 manifest with zero failures.

Next decision:

- finish exact Stage B evaluation of the completed +4K ablation;
- compare +4K, +8K, and native-tokenizer CPT on the predeclared quality/retention frontier;
- only then decide whether any additional fresh-data continuation is justified.

Do not simply repeat the same v0.3 text for another epoch; the +8K late learning
curve was already nearly flat.

Detailed result: `docs/CPT_LEARNING_CURVE_V0_3_RESULTS.md`.

---

## Phase 5 — Tiny OromoLM continued-pretraining proof

**Status: completed for first controlled Gemma native-vs-+8K pilot**

The first proof used the same deterministic six-source Afaan Oromoo pilot text under two tokenization/model configurations:

```text
A: google/gemma-3-1b-pt + native tokenizer
B: initialized Gemma 3 1B + frozen +8K Oromo whole-word tokenizer
```

Training policy:

```text
sequence length: 1024
epochs: 1
learning rate: 2e-5
weight decay: 0.1
gradient accumulation: 16
gradient checkpointing: true
BF16: true
seed/data_seed: 42
GPU: NVIDIA A100-SXM4-80GB
```

Pilot dataset:

```text
train:      29,377 records / 2,001,161 words / 15,539,012 characters
validation:  1,503 records /   102,818 words /    805,382 characters
train/validation overlap: 0
```

Measured result:

| Metric | Native Gemma | Oromo +8K | Change |
| --- | ---: | ---: | ---: |
| Training tokens | 5,708,421 | **4,811,939** | **-15.70%** |
| Optimizer steps | 349 | **294** | **-15.76%** |
| Train wall time | 1,437.05 s | **1,176.71 s** | **-18.12%** |
| Total wall time | 1,450.93 s | **1,189.96 s** | **-17.99%** |
| Throughput | 3,972.59 tok/s | **4,090.03 tok/s** | **+2.96%** |
| Peak reserved VRAM | 12.21 GiB | 12.55 GiB | +2.78% |

This validates the training pipeline and demonstrates a real compute advantage for +8K on the same underlying text.

The quality gate remains open. Raw token-level losses cannot be compared directly across tokenizers. A reconstructed same-text byte-normalized calculation currently places +8K about 6.23% higher in NLL/byte after one epoch, but publication-quality comparison requires an explicit summed-NLL/BPB evaluator.

The first Oromo +8K full attempt also exposed an operational requirement: a 30 GB RunPod overlay filled while serializing the step-200 checkpoint. After removing unneeded native intermediate checkpoints and disabling intermediate saving for the clean rerun, the full +8K experiment completed successfully. This storage event is documented as part of reproducibility rather than treated as a model failure.

Full report: `docs/CPT_PILOT_REPORT.md`

---

## Phase 6 — Extended OromoLM CPT validation

**Status: +4K gate complete; strongest current tokenizer/model candidate selected**

The first Gemma 1B-class proof, exact v0.2 evaluation, and v0.3 fresh-data +8K
learning curve are complete. The next phase is not a blind model-size increase;
it is a controlled quality/efficiency follow-up comparing additional fresh-data
+8K adaptation against a +4K model-level ablation.

Exact three-way document-reset BPB evaluation is now complete on the frozen 1,503-record Oromo validation set:

| Model state | Exact BPB |
| --- | ---: |
| Original Gemma | 2.670046 |
| Native tokenizer + Oromo CPT | **1.733832** |
| OromoLM +8K + Oromo CPT | 1.863339 |

The native-tokenizer CPT arm is the current quality benchmark. OromoLM +8K improves substantially over base Gemma but remains approximately **7.47% higher/worse in BPB** than native-tokenizer CPT after one epoch.

Current state:

- frozen general-language control and +5% retention ceiling established;
- +8K bounded fresh-data continuation completed and evaluated through step 1,470;
- +4K two-stage ablation training completed through step 1,517;
- +4K Stage A exact Oromo BPB measured at **1.844463004**;
- +4K Stage B exact Oromo BPB measured through step 1,517;
- +4K crossed both native CPT and +8K by step 750;
- best measured +4K Oromo BPB: **1.720890950** at step 1,517;
- +4K WikiText retention PASS at steps 1,250 (**1.030453326**) and 1,517 (**1.030463994**);
- +4K Stage B checkpoints and final model preserved with **66/66 files verified**.

Decision:

**Gemma +4K is the strongest current tokenizer/model candidate under the frozen evaluation gate.**

Required next work:

- preserve and hash the new Stage B Oromo/WikiText evaluation outputs;
- complete source-level and paired per-record analysis;
- expand OromoBench and downstream generation/human evaluation;
- use +4K as the leading path when designing the next scaled CPT experiment, unless new evidence overturns it;
- do not spend more compute repeating the same plateaued continuation text.

Only after this phase should the project decide whether to keep Gemma +8K, revisit another base family, alter augmentation budget, or proceed toward scaled CPT.

---

## Phase 7 — Continued pretraining at selected scale

**Status: planned**

Primary objective:

Transfer a capable pretrained model's general reasoning and language abilities toward stronger Afaan Oromoo modeling through raw-text continual pretraining.

Important controls:

- Oromo/general-language mixture strategy;
- replay data where appropriate;
- learning-rate conservatism;
- checkpoint evaluation;
- catastrophic-forgetting checks;
- training-token accounting;
- exact data manifests.

---

## Phase 8 — Supervised fine-tuning

**Status: planned**

Only after the base model demonstrates meaningful Afaan Oromoo language modeling suitable for the OromoLM family.

SFT goals may include:

- Oromo instruction following;
- question answering;
- summarization;
- translation;
- structured generation;
- conversational behavior.

LoRA or QLoRA may be used where appropriate, but parameter-efficient tuning does not substitute for language acquisition through CPT.

---

## Phase 9 — OromoBench

**Status: v0.1 specification and item schema established; dataset and human-review workflow not yet built**

The benchmark design is documented in [OromoBench v0.1](OROMOBENCH_SPEC.md). The item schema and zero-count manifest template are in `benchmarks/oromobench/v0.1/`. This is a design milestone only: no item collection, annotation, private test set, frozen benchmark, or leaderboard is claimed. The existing 1,503-record CPT validation set remains separate and must not be reused.

The next OromoBench work is source/reviewer inventory, annotation-guide preparation, a small development-only pilot, and then contamination-audited held-out data. Do not rerun completed +4K model experiments as a substitute for benchmark construction.

Evaluation categories:

- orthography;
- grammar;
- morphology;
- vocabulary;
- comprehension;
- summarization;
- translation;
- reasoning;
- factuality;
- instruction following;
- safety.

Benchmark data must remain separated from training data. See [the OromoBench specification](OROMOBENCH_SPEC.md) and [research evidence index](RESEARCH_EVIDENCE_INDEX.md).

---

## Phase 10 — Model release engineering

**Status: planned**

Before public release:

- model card;
- tokenizer card;
- training-data summary;
- license review;
- reproducibility notes;
- benchmark report;
- inference examples;
- limitations;
- safety evaluation;
- artifact checksums.

Model releases must use the `OromoLM-<size>` family convention. Instruction-tuned and specialized variants add a clear suffix, such as `OromoLM-1B-Instruct` or `OromoLM-1B-Translate`.

---

## Phase 11 — Applications

**Status: future**

Potential downstream systems:

- OromoLM-Instruct chat model;
- translation;
- retrieval/RAG;
- search;
- spelling/grammar tools;
- embeddings;
- ASR;
- TTS;
- developer API.

Applications come after validated model infrastructure, not before it.

---

## Immediate next milestone

The project is currently here:

```text
✅ Production corpus v0.1.2
✅ Source registry + source-level manifest framework
✅ Wikimedia omwiki source qualified and frozen
✅ VOA Afaan Oromoo via WURA source qualified and frozen
✅ WaxalNLP Oromo ASR source qualified and frozen
✅ MADLAD-400 Oromo technical + quality qualification complete
✅ MADLAD provenance recovery: 1,917 records / 1,874,398 tokens mapped to official v1.5 URLs
✅ MADLAD recovered-domain inventory: 182 domains
✅ MADLAD-400 Oromo v0.2 approved under upstream ODC-BY dataset license
✅ HPLT 3.0 gaz_Latn v0.1 approved/frozen: 26,655 records / 19,771,727 tokens
✅ Michsethowusu Oromo Sentiments cleaned subset approved: 193,681 records / 3,877,136 tokens
✅ Michsethowusu English–Oromo cleaned monolingual subset approved: 45,048 records / 1,185,406 tokens
✅ Glot500 Oromo source-partitioned subset approved: 80,069 records / 5,913,656 tokens; mtdata held
✅ Official CC100 Oromo audit closed: 5,603-row residual preserved but not promoted due to redundancy
✅ FineWeb2 `gaz_Latn` v0.1 approved/frozen: 22,205 records / 11,706,955 tokens
✅ GlotCC V1 `gaz-Latn` approved/frozen: 2,109 records / 1,716,558 tokens
✅ AllenAI NLLB `gaz_Latn` approved/frozen: 1,101,371 records / 16,701,572 tokens
✅ mOSCAR V2 `gaz_Latn` approved/frozen: 12,215 records / 820,958 tokens
✅ Mozilla Common Voice Oromo 27.0 approved/frozen: 18,367 records / 170,146 tokens
✅ 50M minimum corpus milestone achieved
✅ Current accepted 48K-reference corpus measurement: 94,230,190 tokens (94.23% of 100M; 5,769,810 remaining)
✅ Frozen tokenizer evaluation
✅ Multilingual/custom tokenizer baselines
✅ Native causal-LM tokenizer benchmark (Phase 4A)
✅ Whole-word augmentation study (Phase 4B1)
✅ Internal AddedToken subword experiment rejected (Phase 4B2)
✅ Cleaned Gemma +8K tokenizer frozen as training candidate
✅ Dual-tokenizer workload audit + deterministic packing
✅ Native-vs-+8K 10-step GPU smoke tests
✅ First controlled Gemma native-vs-+8K CPT pilot
✅ Exact summed-NLL / BPB evaluation
✅ +8K v0.3 fresh-data continuation + retention gate
✅ +4K two-stage model-level ablation training
✅ +4K Stage A exact BPB: 1.844463004
✅ +4K Stage B exact BPB curve complete
✅ +4K WikiText retention PASS
✅ +4K selected over +8K/native under frozen gate
        ↓
🔄 Expand accepted OromoCorpus from 94.23M toward the preferred 100M target
        ↓
🔄 Improve corpus domain/dialect balance while expanding toward 100M / publisher cluster
```

The immediate data task is to qualify a final high-yield source family capable of contributing roughly 5.94M net-new reference tokens toward the preferred 100M target; CulturaX is the next active candidate, with Mozilla Common Voice Oromo 27.0 retained as a paused supplemental source. Each new source must pass provenance review, conservative quality processing, exact and near cross-source deduplication, and source-level manifest/report freezing before its tokens are added to the planning total.

Tokenizer/base-model research may continue in parallel, and a tiny CPT proof may validate the training architecture, but scaled continued pretraining waits for an evidence-backed expanded corpus.
