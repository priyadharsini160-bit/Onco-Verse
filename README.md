![OncoVerse research arcade](banner.png)

# OncoVerse

**A browser-based cancer bioinformatics project by Priya Dharsini R**

Explore cancer biology, compare public datasets and test how a change in one DNA base affects a sequence comparison. OncoVerse combines six research tools with interactive anatomy, awareness lessons and two games.

[Open OncoVerse](https://priyadharsini160-bit.github.io/Onco-Verse/) · [Check the calculations](VALIDATION.md)

## Try it in two minutes

Download [index.html](index.html) and open it in a modern browser. No installation, server or API key is needed.

1. Open **Research → Genome Lab**. The synthetic pair has three substitutions in 45 bases.
2. Change base 5 of the comparison from T to C. Run the comparison again. Two substitutions remain.
3. Choose **Save to workspace**. Open **Saved** to export your report before refreshing.

## Research tools

| Tool | Input and calculation | Limit |
| --- | --- | --- |
| Genome Lab | Compare two aligned DNA strings or single-record FASTA files, position by position | Equal lengths only. No indels or clinical variant interpretation |
| Gene Expression | Calculate group means and log₂ fold changes, then draw a row-scaled heatmap | Descriptive analysis of normalised linear values. No significance tests |
| Protein Explorer | Rotate a 3D alpha-carbon trace and measure distances in ångströms | First protein chain of the first model. No docking or interaction prediction |
| Cancer Analytics | Compare published incidence counts or relative survival percentages | Population summaries from different countries are kept separate |
| Genomic Ethics | Compare ancestry shares across 33 TCGA cohorts or load matching aggregate counts | Differences in sample composition cannot establish cancer risk or prove bias |
| Workspace | Save results, export CSV tables and compile an HTML report | Session memory only. Export before reloading |

## Data and attribution

- [Oak et al., Genome Medicine (2020), Table 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC7260738/#Tab1) provides aggregate ancestry counts for 9,899 TCGA cases. Credit to the study authors, TCGA researchers and participants.
- [RCSB PDB 1TUP](https://www.rcsb.org/structure/1TUP) provides the p53 chain A alpha-carbon coordinates for residues 94–289.
- [IARC Global Cancer Observatory, India](https://gco.iarc.who.int/media/globocan/factsheets/populations/356-india-fact-sheet.pdf) provides 2024 estimates of new cases.
- [NCI SEER, female breast cancer](https://seer.cancer.gov/statfacts/html/breast.html) provides US relative survival by stage for 2016–2022.
- Educational sources include [WHO](https://www.who.int/news-room/fact-sheets/detail/cancer), [NCI](https://www.cancer.gov/types) and [ICMR](https://www.icmr.gov.in/ethical-guidelines-for-application-of-artificial-intelligence-in-biomedical-research-and-healthcare).

Embedded data are snapshots. Source pages may change. The sequence and expression examples, cell growth model and ethics scenarios are illustrative. Check original sources and reuse terms before redistributing data.

## Privacy and intended use

For education and exploration only. No medical advice, diagnosis or treatment selection. Use synthetic or public data only. Never upload patient records or identifying information to the repository. The app processes inputs locally. Hosting providers and external reference sites may receive ordinary web requests.

## Development

The single HTML file contains the CSS, JavaScript, Canvas graphics, SVGs and data. The app works offline. External references need internet access. Development was assisted by ChatGPT.

See [Validation](VALIDATION.md) for reproducible checks and [practice data](practice.csv) for a small expression matrix.

## Roadmap

- Add independent checks against reference bioinformatics tools.
- Expand keyboard and screen-reader testing.
- Add versioned data updates with source dates.
