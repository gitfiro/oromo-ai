# OromoLM +4K research evidence index

**Status:** Evidence index assembled from existing committed records. No training or previously completed evaluation was rerun.
**Audit baseline:** `main` commit `3cf0d91553f1dca8049e597c0e09b3fa5ec22e30`.
**Candidate:** Gemma 3 1B +4K Oromo lexical augmentation, two-stage CPT.

## 1. Decision supported by existing evidence

The +4K candidate is the strongest current candidate **under the frozen evaluation protocol**. This is a provisional research selection, not a final production-model release decision.

| Existing measurement | Result |
|---|---:|
| Untouched Gemma exact Oromo BPB | 2.670045532 |
| Native-tokenizer CPT exact Oromo BPB | 1.733832395 |
| +8K v0.3 exact Oromo BPB | 1.734823064 |
| +4K Stage B, step 1,517 exact Oromo BPB | **1.720890950** |
| +4K step 1,250 WikiText BPB | 1.030453326 |
| +4K step 1,517 WikiText BPB | 1.030463994 |
| Predeclared WikiText ceiling | 1.063917363 |

Lower BPB is better. Both reported +4K WikiText checkpoints passed the existing retention gate.

Paired-record analysis already reported in the experiment record:
- 1,503/1,503 validation records matched by text SHA-256.
- +4K beat native CPT on 860 records and was worse on 643.
- +4K beat +8K on 1,086 records and was worse on 417.
- Paired 10,000-resample bootstrap intervals: +4K vs native `[-0.020199325, -0.007414796]`; +4K vs +8K `[-0.053106421, -0.043233026]`.
- +4K beats +8K on all six source groups and native CPT on five of six. Wikimedia is the documented source-level regression versus native CPT.

These are existing results. This index does not regenerate or independently re-score them.

## 2. Canonical committed experiment inputs

| Purpose | Committed artifact |
|---|---|
| +4K tokenizer manifest and file hashes | `tokenizer/augmentation/artifacts/gemma-3-1b-pt-oromo-4k/manifest.json` |
| Initialized model manifest and file hashes | `models/initialization/oromolm-gemma-3-1b-pt-4k-v0.1/initialization_manifest.json` |
| Stage A training configuration | `training/configs/oromolm-4k-cpt-rerun-v0.2.json` |
| Stage B training configuration | `training/configs/oromolm-4k-cpt-learning-curve-v0.3.json` |
| Fresh continuation corpus manifest | `training/data/oromocorpus-cpt-continuation-v0.3/manifest.json` |
| +4K packed continuation manifest | `training/packed/oromocorpus-cpt-continuation-v0.3/oromo4k/seq1024/manifest.json` |
| Exact BPB evaluator | `training/tools/evaluate_bpb.py` |
| Existing BPB protocol tests | `tests/training/test_bpb_protocol.py` |
| Predeclared ablation design | `docs/CPT_4K_ABLATION_PROTOCOL.md` |
| Full result and paired analysis | `docs/CPT_4K_ABLATION_RESULTS.md` |

### Key artifact SHA-256 values already recorded

| Artifact | SHA-256 |
|---|---|
| +4K tokenizer JSON | `cc2d83cbb65454deee2e274d8596ea0941ff3884e93b63df8fd7c0f84364b673` |
| Initialized +4K model safetensors | `194bd10595d1e6b7b91c4c671349956a80f96b8605010ae87e7b4c9d1c96a518` |
| Continuation source JSONL | `814f52575f4e4e38ff64b98b01bbe3837d17129cc2628d43cd8e571d1d2b298d` |
| +4K packed continuation train JSONL | `f0112a2256bce93d23c4f34ecfa633302b126e1f3ccf04e2db882e0a4299c38a` |
| +4K packed validation JSONL | `e114d331ff673686f02bbf951cddbfe493a0e3e709866a3b356de7d384180314` |

The tokenizer and initialized model hashes identify the **initialization artifacts**, not the final trained Stage B checkpoint.

## 3. Preserved training output versus Git-tracked output

The result report records that the full +4K experiment was copied to the local research environment under:

`preserved/4k-ablation-2026-10-14/`

The reported preservation check covered 66 files with zero failures and approximately 18 GB total size. The report says the preserved set includes Stage A and Stage B model artifacts, checkpoints, tokenizer/configuration/training state, Stage A BPB output and a SHA-256 preservation manifest.

**Important boundary:** the individual Stage B Oromo/WikiText evaluation JSON files and the complete 66-file preservation manifest are not present in the inspected Git tree. This index does not invent their filenames or hashes and does not claim they have been published to Git. They remain a packaging handoff item from the local preserved directory. Do not rerun inference to recreate them if the original files are available.

## 4. Evidence package completion checklist

- [x] Existing tokenizer manifest and tokenizer SHA-256 referenced.
- [x] Existing initialization manifest and initialized model SHA-256 referenced.
- [x] Existing Stage A and Stage B configurations referenced.
- [x] Existing training-data and packed-data manifests referenced.
- [x] Existing evaluator and protocol tests referenced.
- [x] Existing aggregate, source-level, paired-record and bootstrap results summarized.
- [x] Existing 66/66 preservation claim recorded with its correct scope.
- [ ] Copy the original preservation manifest and original Stage B evaluation JSON outputs from the preserved local directory into a versioned release/evidence bundle, without rerunning evaluation.
- [ ] Record the final Stage B checkpoint's actual file hashes from that manifest and connect them to the exact evaluation JSON files.
- [ ] Review the bundle for credentials, private paths, restricted source text and other non-public artifacts before publishing.

## 5. What must not be repeated

The following work is already complete and is not a next action:
- +4K tokenizer benchmark and augmentation selection.
- Stage A +4K training.
- Stage B +4K continuation and learning curve.
- Frozen Oromo BPB evaluation and the two reported WikiText retention checks.
- Six-source comparison, paired-record comparison and 10,000-resample paired bootstrap.
- Existing BPB protocol unit tests.

Do not rerun these for reassurance. Only investigate a specific reproducibility defect, a newly discovered integrity mismatch, or a material methodological flaw.

## 6. Next evidence work

1. Recover and package the original 66-file preservation manifest and original evaluation JSON outputs from the preserved local directory.
2. Use their existing hashes and metadata to close the evidence chain; no model inference.
3. Build the new OromoBench dataset under `docs/OROMOBENCH_SPEC.md`. Its test set must be new, isolated from the training corpus and not reused from the existing 1,503-record CPT validation set.
4. Run the first OromoBench model evaluation only after the benchmark's content, splits, scoring, and human-review gates are frozen.

**Decision rule:** new work must close a named evidence gap or add a new evaluation capability. Repeating an already-completed measurement without a reason is out of scope.
