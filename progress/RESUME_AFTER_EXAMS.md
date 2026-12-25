# MOE-055 — Resume After Exams

Archive created: 20261225_220815_UTC

## Fixed research objective

Compress the complete `dphn/dolphin-2.7-mixtral-8x7b` model
(approximately 46.7B parameters) to a whole-model average of
**0.55 effective BPW**, without changing the target.

Long-term goals remain:
- 100K-token context research.
- 4GB-VRAM laptop deployment.
- Preserve useful model capabilities.

These goals have NOT been achieved.

## Source model

- Repository: `dphn/dolphin-2.7-mixtral-8x7b`
- Pinned revision: `61fe3409c6dad76cdbc1afcff546d2055a4755e9`
- Architecture: MixtralForCausalLM
- Layers: 32
- Experts per layer: 8
- Active experts per token: 2
- Hidden size: 4096
- Intermediate size: 14336
- Original indexed tensors: 995
- Original shards: 19
- Source index SHA256: `3e47c4774b603439511d26634cf7b518e64f59669d975287daef7e34ff61b096`
- Original shard storage: 86.991 GiB

All source shards remain in their original Drive folder:
`/content/drive/MyDrive/MOE-055/02_Original_Model_Checkpoints/dolphin-2.7-mixtral-8x7b`

Do NOT redownload the model.

## Infrastructure

- Google Colab Tesla T4 during the recorded experiments.
- Google Drive project root: `/content/drive/MyDrive/MOE-055`
- GitHub repository: https://github.com/mananmodi1487/MOE-055
- Hugging Face repository: https://huggingface.co/wofyyyyyy/moe-055-dolphin-mixtral-8x7b
- GitHub and Hugging Face credentials remain in Colab Secrets.
- Never put tokens into chat or public files.

## Completed experiments

- EXP0001–EXP0006: initial binary/SVD/ITQ/QAT investigations.
- EXP0007: two-branch residual binary single-matrix baseline.
- EXP0008: seven representative matrix types.
- EXP0009: byte-matched randomized FP16 SVD comparison.
- EXP0010: all 995 indexed tensors and 19 shards inventoried.
- EXP0011: 21 stratified matrices across layers 15/31 and experts 0/7.
- EXP0012: 12 initialization-only rotation/ITQ comparisons.

## EXP0010 global storage census

- Parameters: 46,702,809,088
- Original logical size: 86.991 GiB
- Target whole-model storage: 2.990 GiB
- Maximum average BPW for large matrices under the census assumptions:
  0.549565

The whole-model 0.55 BPW target remains NOT ACHIEVED.

## EXP0011

- 21/21 sampled matrices completed.
- Actual serialized BPW stayed below 0.55.
- Artifact reload checks passed.
- Reconstruction quality was weak on several attention and expert matrices.
- Layer 0 results did not generalize uniformly to layers 15 and 31.

Report:
`08_Experiment_Logs/EXP0011_STRATIFIED_GENERALIZATION.json`

GitHub commit:
`a63ea7326ddd8d00773b54ae59b5f1006d6ffec4`

## EXP0012 findings

12/12 artifacts completed and reload-verified.
No QAT was performed.

| Sample | Identity ITQ6 | Identity ITQ50 | Orthogonal + ITQ50 |
|---|---:|---:|---:|
| L15 Attention Q | 0.705148 | 0.680231 | 0.679149 |
| L31 Attention Q | 0.716403 | 0.692331 | 0.691004 |
| L15 Expert W2 | 0.811563 | 0.796120 | 0.795945 |
| L31 Expert W1 | 0.823103 | 0.808738 | 0.808370 |

Interpretation:
- Extending Joint-ITQ from 6 to 50 iterations improved initialization on all four samples.
- Random orthogonal initialization produced an additional but comparatively small improvement.
- This is an initialization result, not proof of end-to-end language-model quality.
- `sign_flip_fraction_during_itq` measures disagreement between initial and final signs, not per-iteration oscillation.
- Lambda and kurtosis values are diagnostics, not fixed pass thresholds.

Report:
`08_Experiment_Logs/EXP0012_INTERNAL_LATENT_ROTATION_ABLATION.json`

SHA256:
`373d5e02231b27d3e0c16cf81cf3f90c8720dfab6f9644110ee0bb12b3d15e56`

GitHub commit:
`aea400aa8f014348da79fe4814c446d150819369`

## Important preserved Drive locations

Original source:
`02_Original_Model_Checkpoints/dolphin-2.7-mixtral-8x7b`

Extracted tensor inputs:
`03_Extracted_Model_Tensors`

Experiment artifacts:
`04_Compression_Experiments`

Compressed model checkpoints:
`05_Compressed_Model_Checkpoints`

Training/resume checkpoints:
`06_Training_Artifacts`

Benchmark results:
`07_Benchmark_Results`

Experiment reports:
`08_Experiment_Logs`

Final-model destination:
`09_Final_Model`

Do not delete or rename these folders.

## Next work after exams

Recommended next milestone:

**Functional evaluation and teacher-offload feasibility pilot.**

1. Build an evaluation harness for teacher/student next-token KL and held-out perplexity.
2. Test whether the 47B teacher can be executed through practical CPU/disk offloading on the available Colab runtime.
3. Do a small calibration pilot before planning long KD-QAT training.
4. Keep 0.55 BPW as a strict global storage constraint.
5. Continue testing shared expert bases and expert-aware allocation only after their storage and quality are measured.

Do not start a long full-model KD run without first verifying teacher execution and the evaluation harness.

## How to resume

1. Open the same Google Colab MASTER NOTEBOOK.
2. Mount Google Drive.
3. Confirm the project root exists.
4. Read this document and `PROJECT_STATE.json`.
5. Inspect the experiment reports and artifact manifest.
6. Resume from the next unfinished research milestone.

Colab runtime memory is temporary. Drive files and the archive are the persistent project state.

## Archive

This archive preserves reports, notebook input history, metadata, experiment NPZ artifacts
(if included in the bundle), and a file manifest.

Original 87 GiB source shards, extracted source tensors and training checkpoints
remain in their canonical project folders on Drive; they are not duplicated
inside the portable ZIP.
