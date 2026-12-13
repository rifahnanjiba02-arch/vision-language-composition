# MACCO baseline comparison — quick view

Scores are percentages; each table cell shows **clean / noisy**. Bold values exceed the fixed baseline on the same cases, without implying statistical significance. The three **Mixed + noise** rows are means over training seeds 0, 1, and 2; other variants are single runs. The [full CSV](independent_macco_baseline_comparison.csv) retains all 60 evaluation cases and the three-seed standard deviations. [Per-seed scores](independent_macco_combined_per_seed_comparison.csv) are available separately.

## Result patterns

- **Pixel noise:** COCO clean image→text R@1 rises 1.2 points, COCO noisy text→image R@1 rises 1.0 point, and noisy Sugar-Crepe Attribute rises 1.408 points. Clean Talk2Car text→image R@5 falls 6.0 points.
- **Talk2Car data:** Talk2Car clean image→text R@5 rises 3.6 points, while COCO clean image→text and text→image R@1 fall 2.0 and 2.4 points. In the mixed-data control, Talk2Car clean image→text rises 3.8 points but clean text→image falls 7.2 points.
- **CML with mixed data and noise:** Across three seeds, it changes COCO clean image→text R@1 by +0.133 point, noisy image→text R@1 by −0.267 point, and Talk2Car clean image→text R@5 by 0.000 point relative to the matched four-loss arm. The changes do not show a consistent gain.
- **Individual object masks:** Against the matched single-box control, Talk2Car noisy text→image R@5 rises 1.6 points while COCO noisy image→text R@1 falls 0.4 point. In the three-seed mixed-data, noise, and CML run, masks change Talk2Car clean image→text R@5 by +0.200 point and COCO clean image→text R@1 by −0.200 point relative to its matched CML arm.
- **Winoground and MMVP:** The three-seed masked arm raises noisy Winoground Group by 0.585 point against baseline, while noisy MMVP Avg. falls 3.457 points.

## COCO

### Project test

| Variant | Image→text R@1 (clean / noisy) | Text→image R@1 (clean / noisy) |
|---|---:|---:|
| Baseline | 64.8 / 63.2 | 61.8 / 58.8 |
| W1 weights | **65.0** / **63.6** | **63.0** / 58.2 |
| CML | 64.8 / 63.2 | 61.8 / **59.0** |
| Pixel noise | **66.0** / 62.8 | 60.4 / **59.8** |
| Talk2Car data | 62.8 / 61.4 | 59.4 / 57.2 |
| Mixed, single box | **65.0** / 62.0 | 59.6 / 57.2 |
| Mixed, individual object masks | **65.0** / 61.6 | 59.4 / 57.2 |
| Mixed + noise, 4 losses | 64.7 / 62.0 | 60.3 / 57.6 |
| Mixed + noise + CML | 64.8 / 61.7 | 60.2 / 57.5 |
| Mixed + noise + CML + individual masks | 64.6 / 61.5 | 60.1 / 57.6 |

<details>
<summary>COCO validation</summary>

| Variant | Image→text R@1 (clean / noisy) | Text→image R@1 (clean / noisy) |
|---|---:|---:|
| Baseline | 63.2 / 61.8 | 57.8 / 58.6 |
| W1 weights | 62.8 / 61.6 | 57.2 / 58.6 |
| CML | 63.0 / **62.0** | 57.4 / 58.4 |
| Pixel noise | 63.2 / 61.8 | 57.6 / 58.0 |
| Talk2Car data | 59.2 / 58.4 | 55.8 / 57.4 |
| Mixed, single box | 61.6 / 59.4 | 56.2 / 57.2 |
| Mixed, individual object masks | 61.6 / 59.2 | 56.0 / 57.6 |
| Mixed + noise, 4 losses | 61.2 / 58.9 | 57.2 / 57.4 |
| Mixed + noise + CML | 61.4 / 59.1 | 57.1 / 57.3 |
| Mixed + noise + CML + individual masks | 61.2 / 59.1 | 57.2 / 57.4 |

</details>

## Talk2Car

### Project test

| Variant | Image→text R@5 (clean / noisy) | Text→image R@5 (clean / noisy) |
|---|---:|---:|
| Baseline | 2.4 / 2.2 | 13.6 / 10.2 |
| W1 weights | **2.6** / 2.2 | 13.4 / 8.2 |
| CML | 2.4 / 2.2 | 13.6 / 10.2 |
| Pixel noise | 2.2 / 2.2 | 7.6 / 6.4 |
| Talk2Car data | **6.0** / **3.8** | 8.4 / **11.4** |
| Mixed, single box | **6.2** / **3.8** | 6.4 / 8.8 |
| Mixed, individual object masks | **6.2** / **3.8** | 6.8 / **10.4** |
| Mixed + noise, 4 losses | **5.1** / **4.1** | 7.5 / **10.3** |
| Mixed + noise + CML | **5.1** / **4.1** | 7.4 / **10.6** |
| Mixed + noise + CML + individual masks | **5.3** / **4.1** | 7.3 / **10.4** |

<details>
<summary>Talk2Car validation</summary>

| Variant | Image→text R@5 (clean / noisy) | Text→image R@5 (clean / noisy) |
|---|---:|---:|
| Baseline | 3.8 / 3.0 | 22.4 / 17.8 |
| W1 weights | 3.8 / 2.8 | 22.4 / 17.4 |
| CML | 3.8 / 3.0 | 22.4 / 17.8 |
| Pixel noise | 3.8 / **3.8** | 21.2 / **19.4** |
| Talk2Car data | **7.2** / **5.2** | 12.8 / 8.8 |
| Mixed, single box | **7.2** / **4.8** | 19.4 / **19.2** |
| Mixed, individual object masks | **7.0** / **4.8** | 18.8 / **19.0** |
| Mixed + noise, 4 losses | **7.1** / **5.6** | 10.3 / **18.6** |
| Mixed + noise + CML | **7.0** / **5.6** | 10.4 / **18.6** |
| Mixed + noise + CML + individual masks | **6.9** / **5.5** | 9.5 / **18.7** |

</details>

## Sugar-Crepe

| Variant | Relation (clean / noisy) | Attribute (clean / noisy) |
|---|---:|---:|
| Baseline | 69.986 / 67.212 | 71.942 / 70.647 |
| W1 weights | 69.844 / **67.425** | 71.805 / 70.501 |
| CML | 69.915 / **67.283** | **72.138** / 70.647 |
| Pixel noise | 69.559 / **68.919** | **72.126** / **72.055** |
| Talk2Car data | **70.768** / **69.630** | 70.261 / 70.169 |
| Mixed, single box | 69.417 / **68.919** | 71.213 / 70.010 |
| Mixed, individual object masks | 69.559 / **69.061** | 71.252 / 69.811 |
| Mixed + noise, 4 losses | 69.559 / **69.440** | 71.087 / 70.547 |
| Mixed + noise + CML | 69.488 / **69.488** | 71.118 / **70.703** |
| Mixed + noise + CML + individual masks | 69.678 / **69.606** | 71.049 / 70.610 |

## Winoground and MMVP

| Variant | Winoground Group (clean / noisy) | MMVP Avg. (clean / noisy) |
|---|---:|---:|
| Baseline | 8.187 / 6.433 | 20.000 / 19.259 |
| W1 weights | 8.187 / 6.433 | 20.000 / 19.259 |
| CML | 8.187 / 5.848 | 20.000 / 19.259 |
| Pixel noise | 7.602 / 5.263 | 18.519 / **20.000** |
| Talk2Car data | 7.018 / 5.848 | 15.556 / 17.037 |
| Mixed, single box | **8.772** / 5.848 | 17.037 / 17.037 |
| Mixed, individual object masks | **8.772** / 5.848 | 17.037 / 17.037 |
| Mixed + noise, 4 losses | **8.577** / **6.823** | **20.247** / 15.556 |
| Mixed + noise + CML | **8.577** / **7.018** | **20.494** / 15.556 |
| Mixed + noise + CML + individual masks | **8.577** / **7.018** | **20.247** / 15.802 |
