# MACCO baseline comparison — quick view

Scores are percentages. Each cell shows **clean / noisy**. Bold values exceed the baseline on the same fixed cases; bold is a visual marker, not a significance test. The [full CSV](independent_macco_baseline_comparison.csv) retains all 60 evaluation rows, including Recall@10.

## Result patterns

- **Pixel noise:** COCO clean image→text R@1 rises 1.2 points, COCO noisy text→image R@1 rises 1.0 point, and noisy Sugar-Crepe Attribute rises 1.408 points. Clean Talk2Car text→image R@5 falls 6.0 points.
- **Talk2Car data:** Talk2Car clean image→text R@5 rises 3.6 points, while COCO clean image→text and text→image R@1 fall 2.0 and 2.4 points. In the mixed-data control, Talk2Car clean image→text rises 3.8 points but clean text→image falls 7.2 points.
- **CML:** Adding it to the mixed-data and noise run raises COCO clean image→text R@1 by 0.4 point and Talk2Car clean image→text R@5 by 0.2 point. Most other scores are unchanged or move only slightly.
- **Individual object masks:** Against the matched mixed-data control, Talk2Car text→image R@5 rises 0.4 point clean and 1.6 points noisy, while COCO noisy image→text R@1 falls 0.4 point. Changes across the other benchmarks are mixed.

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
| Mixed + noise, 4 losses | **65.6** / 62.2 | 59.8 / 57.4 |
| Mixed + noise + CML | **66.0** / 62.2 | 59.8 / 57.2 |
| Mixed + noise + CML + individual masks | **65.8** / 62.0 | 60.0 / 57.4 |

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
| Mixed + noise, 4 losses | 61.2 / 59.4 | 57.2 / 57.0 |
| Mixed + noise + CML | 61.4 / 59.6 | 57.2 / 57.0 |
| Mixed + noise + CML + individual masks | 61.2 / 59.8 | 56.8 / 57.0 |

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
| Mixed + noise, 4 losses | **5.0** / **4.0** | 7.6 / **13.4** |
| Mixed + noise + CML | **5.2** / **4.0** | 7.6 / **13.4** |
| Mixed + noise + CML + individual masks | **5.2** / **3.6** | 7.4 / **13.2** |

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
| Mixed + noise, 4 losses | **6.6** / **6.0** | 9.6 / **18.4** |
| Mixed + noise + CML | **6.6** / **6.0** | 9.6 / **18.4** |
| Mixed + noise + CML + individual masks | **6.2** / **5.8** | 9.6 / **18.4** |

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
| Mixed + noise, 4 losses | 69.417 / **69.346** | 71.000 / 70.647 |
| Mixed + noise + CML | 69.417 / **69.417** | 71.084 / **70.705** |
| Mixed + noise + CML + individual masks | 69.417 / **69.772** | 70.932 / 70.635 |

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
| Mixed + noise, 4 losses | **8.772** / **7.018** | **22.222** / 14.074 |
| Mixed + noise + CML | **8.772** / **7.018** | **22.222** / 14.074 |
| Mixed + noise + CML + individual masks | **8.772** / **7.602** | **21.481** / 14.074 |
