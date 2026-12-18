# Reproducible checks

Open index.html locally. Use Home to return to the launcher. These checks cover example calculations and interface behaviour. They do not establish clinical validity.

| Tool | Test | Expected result |
| --- | --- | --- |
| Genome Lab | Compare AAAA and AGAN | Position 2 is an A to G transition. N is excluded, leaving 2 of 3 matches, or 66.67% identity |
| Genome Lab | Compare AA and AAA | Unequal lengths are rejected |
| Gene Expression | Import practice.csv and generate a heatmap | DEMO_UP gives +1, DEMO_DOWN gives −1 and DEMO_FLAT gives 0 using log₂((mean B + 1)/(mean A + 1)) |
| Protein Explorer | Load p53 and select ARG 248 and ARG 273 | Euclidean distance between alpha carbons rounds to 8.78 Å |
| Genomic Ethics | Select LIHC and LUAD, then East Asian | 100 × (162/361 − 9/478) rounds to 42.99 percentage points |
| Cancer Analytics | Compare localised and distant survival | 100.0 − 33.8 gives 66.2 percentage points |
| Workspace | Save an analysis and download the report | The exported HTML contains the saved summary |
| Ribbon Atlas | Select Breast, then compare cohorts | With the published dataset active, cohort A is BRCA |
| Base Rush | Complete every pair correctly without an error | 15 pairs earn 210 points |
