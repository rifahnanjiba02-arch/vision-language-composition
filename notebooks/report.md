# Independent MACCO ablations and Arm B final model

## Aim and common setup

These notebooks test small changes to one **reduced-scale MACCO training run**. They do not evaluate the authors' released checkpoint. Every trained arm starts afresh from the same original OpenAI CLIP ViT-B/32 weights; the CLIP image and text encoders and MACCO prediction heads are trained. The baseline uses 1,000 COCO image–caption pairs, batch size 32, five epochs, and 160 optimizer updates. Later arms keep that budget. This is a controlled small-scale experiment, not a reproduction of the authors' full-data training result.

The completed work has two parts: **notebooks 00–05 are the ablation series**, and **notebook 06 is the final combined experiment**. Each arm evaluates its own trained encoder on the same fixed cases.

### Data and training protocol

The baseline selects 1,000 distinct COCO train images from the authors' annotated rows. Its 500-image validation and 500-image test pools come from separate COCO validation images. The baseline handoff fixes these rows and the Talk2Car training, validation, and test manifests for later notebooks. Mixed-data notebooks 05 and 06 select the same 500 COCO and 500 Talk2Car training rows (selection seed 505). All arms start from the original OpenAI CLIP checkpoint and train for five epochs with the same 160-update budget. AdamW uses a CLIP learning rate of `5e-7`, a prediction-head learning rate of `1e-3`, 50 warmup steps, then cosine decay. Training uses mixed precision.

Training noise is added after image crop and resize in pixel space, with Gaussian standard deviation `0.07`, and pixels are clamped to `[0, 1]`. Notebook 03 applies it to every training image; notebook 06 applies it independently to each image with probability `0.5` in all three arms. The clean image remains the reconstruction target. The final Arm B uses this 50% schedule.

## Components and comparisons: notebooks 00–06

**Notebook 00 defines the baseline:** COCO data, the original four MACCO losses and weights, the original image/text masking path, and no CML, training noise, or OWL-ViT extra masks. Notebooks 01–04 each start a fresh model and change the listed setting relative to 00. Notebook 05 uses its own matched mixed-data control to test masks. Notebook 06 tests additions in three matched arms across training seeds 0, 1, and 2.

| Notebook or arm | Training pairs | Losses and components used | Direct outcome comparison |
|---|---|---|---|
| [00 Baseline](independent_macco_experiments/00_original_macco_baseline.ipynb) | 1,000 COCO | MCA + MIR + MLM + MIM at original weights; original masks | Reference run |
| [01 W1 weights](independent_macco_experiments/01_loss_weights_only.ipynb) | Same 1,000 COCO | Same four losses and masks; MIR weight 0.1→0.2 and MLM weight 20→25 | 01 versus 00: joint weight change |
| [02 CML](independent_macco_experiments/02_cml_only.ipynb) | Same 1,000 COCO | Original four losses and masks + reviewed-negative CML | 02 versus 00: CML addition |
| [03 Pixel noise](independent_macco_experiments/03_input_pixel_noise_only.ipynb) | Same 1,000 COCO | Original four losses and masks + σ = 0.07 noise on every training image | 03 versus 00: training noise |
| [04 Talk2Car](independent_macco_experiments/04_traffic_data_only.ipynb) | 1,000 Talk2Car | Original four losses; target boxes and rule-based expression tags for masking | 04 versus 00: training data and its annotations |
| [05 Control](independent_macco_experiments/05_mixed_data_owlvit_multi_mask.ipynb) | 500 COCO + 500 Talk2Car | Original four losses; original target-box masking; no CML or training noise | Matched reference for 05 mask arm |
| [05 Mask arm](independent_macco_experiments/05_mixed_data_owlvit_multi_mask.ipynb) | Same mixed 1,000 | 05 control + separate OWL-ViT extra-object masks and auxiliary MIM | Mask arm versus 05 control |
| [06 Arm A](independent_macco_experiments/06_mixed_traffic_pixel_noise_cml.ipynb) | Same mixed 1,000 | Original four losses + σ = 0.07 noise with 50% chance per image | Matched reference for 06 B |
| **[06 Arm B (final)](independent_macco_experiments/06_mixed_traffic_pixel_noise_cml.ipynb)** | Same mixed 1,000 | Arm A + reviewed-negative CML | B versus A: CML addition |
| [06 Arm C](independent_macco_experiments/06_mixed_traffic_pixel_noise_cml.ipynb) | Same mixed 1,000 | Arm B + separate OWL-ViT extra-object masks and auxiliary MIM | C versus B: mask addition |

### Flow through each experiment

Each flow starts from a **fresh OpenAI CLIP checkpoint**, trains the CLIP encoders and MACCO heads, and ends with the same fixed clean/noisy evaluation. The branches in 05 and 06 are separately trained models, not successive fine-tuning of one checkpoint.

| Notebook | Data and annotation → training → comparison |
|---|---|
| **00 Baseline** | 1,000 COCO pairs + authors' prepared text tags and phrase boxes → original text/image masks + four MACCO losses → train five epochs → establish reference scores. |
| **01 Weights** | Same COCO pairs and masks → change MIR and MLM coefficients in the four-loss objective → train a new model → compare its scores with 00. |
| **02 CML** | Same COCO pairs + approved wrong captions → four original losses + CML on reviewed pairs → train a new model → compare with 00. |
| **03 Pixel noise** | Same COCO pairs → crop/resize, then add pixel noise to every training image → four original losses with clean reconstruction targets → compare with 00. |
| **04 Traffic data** | 1,000 Talk2Car expressions + official target boxes → match fixed object/relation/attribute terms for masks → four original losses → compare with 00. |
| **05 Multi-object masks** | Same 500 COCO + 500 Talk2Car pairs → train **control** with original masks; independently train **mask arm** with OWL-ViT extra boxes, one mask per object, and auxiliary MIM → compare the two arms. |
| **06 Combined** | Same mixed pairs + 50% training-noise schedule → independently train **A** (four losses), **B** (A's setup + CML), and **C** (B's setup + individual object masks), at seeds 0/1/2 → compare B−A and C−B; select B. |

Notebook 01 changes two weights together, so it cannot isolate either coefficient. Notebook 04 changes the training domain and its masking annotations together. We did not remove MCA, MIR, MLM, or MIM one at a time. The final selected model is **Arm B**; OWL-ViT masks are evaluated in Arms 05 Mask and 06 C but are not part of the final model.

Talk2Car training uses official referring expressions and target boxes. Its object, relation, and attribute tags are rule-based. Only the object-mask ablation arms use OWL-ViT: in [05](independent_macco_experiments/05_mixed_data_owlvit_multi_mask.ipynb), it finds up to three additional objects mentioned in an expression. It found extra boxes in 257 of 500 selected Talk2Car rows; 599 separate object masks survived the training crop per epoch. OWL-ViT supplies boxes during those arms' training and is not used when scoring the trained CLIP encoder. The extra-object passes use the full caption; they do **not** learn separate object-to-phrase labels.

**Annotation provenance:** Notebooks 00–06 do not run GroundingDINO or a learned text/scene-graph parser. Notebook 00 loads the authors' prepared COCO annotation TSV, which already contains object, relation, attribute, phrase, and bounding-box fields; the [repository README](../README.md) describes these as precomputed scene-graph and GroundingDINO annotations. Later COCO arms reuse the frozen selection. For Talk2Car, notebooks 04–06 match fixed vocabularies of object names, relation phrases, and attributes against captions and use the dataset's official target boxes. OWL-ViT proposes additional boxes only for the 05 mask arm and 06 Arm C.

## Training network and losses

An image and caption enter the trainable CLIP encoders. MACCO also masks image patches and relation or attribute words, then predicts the hidden content. Alignment losses compare image and text representations; reconstruction losses train the prediction heads and encoders. Evaluation scores the trained, unmasked CLIP image and text embeddings.

| Term | Simple meaning | Baseline weight |
|---|---|---:|
| **MCA** | Match an image to its caption across modalities, including masked views | 1 |
| **MIR** | Keep masked and unmasked representations of the same modality aligned | 0.1 |
| **MLM** | Predict masked caption tokens | 20 |
| **MIM** | Reconstruct masked image patches | 250 |

The baseline total is `MCA + 0.1 × MIR + 20 × MLM + 250 × MIM`. Notebook 01 changes only the MIR and MLM coefficients, giving `MCA + 0.2 × MIR + 25 × MLM + 250 × MIM`.

**CML** adds a margin penalty when the image is more similar to an approved wrong caption than to its correct caption: `max(0, 0.05 + similarity(image, negative) − similarity(image, positive))`, averaged over approved pairs and added at weight 1. The CML-only run used approved negatives for 162 of 1,000 COCO pairs. In the mixed-data selection, 83 of 1,000 pairs matched the approved review file, all from COCO.

The mixed run joins reviewed negatives to the fixed training rows by image path and exact positive caption. It excludes unapproved or token-identical candidates; only rows with a matching approved negative contribute to CML.

**Individual object masking** keeps the usual main MACCO loss and adds one image-reconstruction pass per valid extra OWL-ViT box. Its auxiliary loss is `0.25 × 250 × mean(extra-object MIM)`. A separate box has its own patch mask; boxes are not merged into one mask. Notebook 05 tests this addition without CML or training noise; notebook 06 tests it as Arm C, after Arm B. The final Arm B uses no OWL-ViT boxes or extra-object loss.

## Evaluation and how to read the tables

All arms use fixed 500-pair COCO and Talk2Car validation/test retrieval pools. COCO below shows image→text and text→image **Recall@1**; Talk2Car shows both directions at **Recall@5**. The [full comparison CSV](../results/independent_macco_baseline_comparison.csv) also contains Recall@5/10 where applicable and validation results. Sugar-Crepe tests changed relations (1,406 cases) and attributes (2,146); Winoground Group uses 171 cases and MMVP Avg. uses 135 pairs. Each is scored clean and with the same fixed Gaussian pixel corruption (σ = 0.07). **Higher is better.** Each cell below is `clean / noisy`, in percent.

The three **Mixed + noise** rows are means over training seeds 0, 1, and 2. Other rows are single trained runs. The baseline itself has one training seed, so differences from it are descriptive, not a significance test. Standard deviations for the combined arms are in the [full CSV](../results/independent_macco_baseline_comparison.csv); the [per-seed scores](../results/independent_macco_combined_per_seed_comparison.csv) and [three-seed summary](../results/independent_macco_combined_multi_seed_summary.csv) retain the underlying results.

Notebook 06 isolates the effect of CML (B versus A) and then extra object masks (C versus B) under a fixed data mix and noise schedule. It does not separately isolate the effects of mixing datasets and adding noise. The baseline-to-Arm B comparison also spans one-seed and three-seed results.

## Results

Each cell is `clean / noisy` in percent. The ablation tables include the baseline, four single-variant arms, and both arms of the matched object-mask test.

### Ablation results (00–05)

#### Project retrieval

| Training arm | COCO I→T R@1 | COCO T→I R@1 | Talk2Car I→T R@5 | Talk2Car T→I R@5 |
|---|---:|---:|---:|---:|
| Baseline | 64.8 / 63.2 | 61.8 / 58.8 | 2.4 / 2.2 | 13.6 / 10.2 |
| W1 weights | 65.0 / 63.6 | 63.0 / 58.2 | 2.6 / 2.2 | 13.4 / 8.2 |
| CML | 64.8 / 63.2 | 61.8 / 59.0 | 2.4 / 2.2 | 13.6 / 10.2 |
| Pixel noise | 66.0 / 62.8 | 60.4 / 59.8 | 2.2 / 2.2 | 7.6 / 6.4 |
| Talk2Car data | 62.8 / 61.4 | 59.4 / 57.2 | 6.0 / 3.8 | 8.4 / 11.4 |
| Mixed, single box | 65.0 / 62.0 | 59.6 / 57.2 | 6.2 / 3.8 | 6.4 / 8.8 |
| Mixed, individual masks | 65.0 / 61.6 | 59.4 / 57.2 | 6.2 / 3.8 | 6.8 / 10.4 |

#### Compositional and pair tests

| Training arm | Sugar relation | Sugar attribute | Winoground Group | MMVP Avg. |
|---|---:|---:|---:|---:|
| Baseline | 69.986 / 67.212 | 71.942 / 70.647 | 8.187 / 6.433 | 20.000 / 19.259 |
| W1 weights | 69.844 / 67.425 | 71.805 / 70.501 | 8.187 / 6.433 | 20.000 / 19.259 |
| CML | 69.915 / 67.283 | 72.138 / 70.647 | 8.187 / 5.848 | 20.000 / 19.259 |
| Pixel noise | 69.559 / 68.919 | 72.126 / 72.055 | 7.602 / 5.263 | 18.519 / 20.000 |
| Talk2Car data | 70.768 / 69.630 | 70.261 / 70.169 | 7.018 / 5.848 | 15.556 / 17.037 |
| Mixed, single box | 69.417 / 68.919 | 71.213 / 70.010 | 8.772 / 5.848 | 17.037 / 17.037 |
| Mixed, individual masks | 69.559 / 69.061 | 71.252 / 69.811 | 8.772 / 5.848 | 17.037 / 17.037 |

### Final combined results (06)

These rows are three-seed means. Their matched controls share the same mixed data, pixel-noise schedule, and training budget.

#### Project retrieval

| Training arm | COCO I→T R@1 | COCO T→I R@1 | Talk2Car I→T R@5 | Talk2Car T→I R@5 |
|---|---:|---:|---:|---:|
| Arm A — mixed + noise, four losses | 64.7 / 62.0 | 60.3 / 57.6 | 5.1 / 4.1 | 7.5 / 10.3 |
| **Arm B — Arm A + CML (final)** | 64.8 / 61.7 | 60.2 / 57.5 | 5.1 / 4.1 | 7.4 / 10.6 |
| Arm C — Arm B + individual masks | 64.6 / 61.5 | 60.1 / 57.6 | 5.3 / 4.1 | 7.3 / 10.4 |

#### Compositional and pair tests

| Training arm | Sugar relation | Sugar attribute | Winoground Group | MMVP Avg. |
|---|---:|---:|---:|---:|
| Arm A — mixed + noise, four losses | 69.559 / 69.440 | 71.087 / 70.547 | 8.577 / 6.823 | 20.247 / 15.556 |
| **Arm B — Arm A + CML (final)** | 69.488 / 69.488 | 71.118 / 70.703 | 8.577 / 7.018 | 20.494 / 15.556 |
| Arm C — Arm B + individual masks | 69.678 / 69.606 | 71.049 / 70.610 | 8.577 / 7.018 | 20.247 / 15.802 |

### Matched addition effects

The following differences compare the **adjacent matched arms**, not each arm with the COCO baseline. Values are percentage points; positive means the addition helped that metric.

| Addition and comparator | COCO I→T noisy | Talk2Car I→T clean | Talk2Car T→I noisy | Sugar relation noisy |
|---|---:|---:|---:|---:|
| Individual masks − mixed single box (one seed) | −0.400 | 0.000 | +1.600 | +0.142 |
| Arm B − Arm A: add CML (three-seed mean) | −0.267 | 0.000 | +0.267 | +0.047 |
| Arm C − Arm B: add individual masks (three-seed mean) | −0.200 | +0.200 | −0.200 | +0.119 |

## What the ablations show

All changes below are **percentage points**. The comparator is notebook 00 for 01–04; notebooks 05 and 06 use their matched arms. These selected results show both an improvement and its limit, rather than treating any one score as a general win.

| Tested change | Evidence from the direct comparison | Reading |
|---|---|---|
| 01: increase MIR and MLM weights | Clean COCO text→image R@1 **+1.2**; noisy COCO text→image R@1 **−0.6** | The two-weight change helps one clean retrieval score but does not improve the noisy version. |
| 02: add CML on COCO | Clean COCO image→text and text→image R@1 both **unchanged**; noisy COCO text→image R@1 **+0.2** | With approved negatives on 162/1,000 pairs, standalone CML has little measured effect. |
| 03: add training noise on every COCO image | Noisy Sugar-Crepe Relation **+1.707** and Attribute **+1.408**; clean Talk2Car text→image R@5 **−6.0** | Noise helps these compositional corruption tests but costs traffic retrieval in one direction. |
| 04: train on Talk2Car instead of COCO | Clean Talk2Car image→text R@5 **+3.6**; clean Talk2Car text→image R@5 **−5.2**; clean COCO text→image R@1 **−2.4** | The traffic gain is direction-specific and comes with losses elsewhere. |
| 05: add individual OWL-ViT masks to the mixed control | Noisy Talk2Car text→image R@5 **+1.6**; noisy COCO image→text R@1 **−0.4**; clean Talk2Car image→text R@5 **unchanged** | The one-seed mask result is mixed; it does not establish better object-to-phrase grounding. |
| 06 B versus A: add CML to mixed data + noise | Clean COCO image→text R@1 **+0.133**; noisy COCO image→text R@1 **−0.267**; clean Talk2Car image→text R@5 **unchanged** | The matched three-seed test gives little evidence that CML drives the combined model's gains. |
| 06 C versus B: add individual masks | Noisy Sugar-Crepe Relation **+0.119**; noisy COCO image→text R@1 **−0.2** | Extra masks again give small, mixed changes, so Arm B remains the final choice. |

**Cross-run pattern:** Arm B exceeds the single-seed baseline by **+2.733** on clean Talk2Car image→text R@5 and **+2.276** on noisy Sugar-Crepe Relation, while falling **−6.2** on clean Talk2Car text→image R@5 and **−3.703** on noisy MMVP. The stronger noisy relation score is already present in Arm A (+2.228 versus baseline), so it should not be attributed to CML alone. Baseline-to-Arm B differences describe a combined data/noise/loss change across different numbers of training seeds, not a single-component causal effect.

## Final model: Arm B

Arm B combines mixed data, pixel noise, and CML with the original four losses. Its three-seed mean is 5.1 versus the baseline's 2.4 on clean Talk2Car image→text R@5, but 7.4 versus 13.6 on clean Talk2Car text→image R@5, and 15.556 versus 19.259 on noisy MMVP. Its clean COCO image→text R@1 is 64.8, equal to baseline. These results support traffic image→text improvement, not a claim of broad superiority.

Against Arm A, CML changes mean COCO clean image→text R@1 by only +0.133 points. The CML review matches 83 COCO pairs in the mixed selection. Noisy Talk2Car text→image R@5 varies substantially between training seeds (standard deviation 2.905 points for Arm B). Arm C remains the matched object-mask ablation; its additional masks show mixed changes and are not selected for the final model.

The [readable baseline comparison](../results/independent_macco_baseline_comparison_readable.md) groups every displayed benchmark, and the [compact CSV](../results/independent_macco_baseline_comparison_compact.csv) retains numeric clean/noisy scores and differences from baseline.
