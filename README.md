# Soil Health Index and Yield Analytics

Statistical analysis of farm survey and soil-test data from Boro-season rice farms in **West Bengal, India**: fertilizer use, grain yield trends, soil nutrient quality, a check on lab accuracy, and a **Composite Soil Status Index (CSSI)** built from four soil parameters.

**Tools:** Microsoft Excel (Data Analysis ToolPak), descriptive statistics, hypothesis testing, data-quality checks, composite index construction.

## Files

| File | What it is |
|---|---|
| [Assessment.pdf](Assessment.pdf) | Full write-up: questions, method, tables, charts and conclusions |
| [Data_Analysis.zip](Data_Analysis.zip) | The Excel workbook (`Data_Analysis.xlsx`) with the raw data and every calculation |

## Key findings

| Question | Result |
|---|---|
| Average landholding | **1.06 acres** (standard deviation 0.72 acres) |
| Nitrogen application rate, recent Boro season | **39.9 kg N per acre** (872.5 kg N over 21.88 acres of application area) |
| Fertilizer vs. yield, 2011–2021 | Fertilizer application events rose from **160 to 180** a year, while total grain yield fell from **92,700 to 81,960 kg/acre**. Either soil fertility is declining or extra fertilizer is no longer raising yield. |
| Available soil nitrogen (20 plots) | Mean **63.78 mg/kg**, SD 38.36 mg/kg, range 0.75–140.02. IQR outlier limits (−51.11 to 177.77) flag no outliers, so all plots are kept. |
| Farm samples vs. blind lab replicates | Means differ significantly (Welch's t-test, **p = 0.037**). Variances do not differ significantly (F-test, p = 0.43), though only 5 replicates were available. |

## Data quality notes

- Phosphorus is missing for **15 of 20** plots, too few values to draw conclusions.
- Farmer **WBB2022-019** reports a 1-acre total holding but a 5-acre candidate plot; this record needs checking.
- Only 5 blind replicates were available, which limits the lab-accuracy comparison.

## Composite Soil Status Index (CSSI)

Each soil parameter is normalised against its ideal or average value, and the four are averaged (mean standardisation method):

```
CSSI = ( SOC / SOC_ideal + N / N_ideal + BD / BD_ideal + pH / pH_ideal ) / 4
```

| Parameter | Ideal / reference value | Why it matters |
|---|---|---|
| Soil organic carbon (SOC) | 0.63 % (sample average) | Soil structure, water and nutrient retention |
| Available nitrogen (N) | 63.78 mg/kg (sample average) | Plant growth and chlorophyll |
| Bulk density (BD) | 1.4 g/cm³ (range 1.2–1.6) | Above 1.6 restricts root growth |
| pH | 6.5 (range 5.5–7.5) | Nutrient availability is best near neutral |

A CSSI close to **1** means a healthy soil. Plot scores in this sample range from about **0.72 to 1.51**, which separates plots that need attention from those in good condition.

**Next step:** weight each parameter by its measured effect on yield (correlation or regression) instead of weighting all four equally, and build separate indices for each soil and crop type.
