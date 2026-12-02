# Molecular data for *Cratena pawarshindeorum* — Queensland, Australia record

Supporting data for:

> Mishra, A.K., Cobb, G., Shimpi, G.G., Apte, D. Molecular confirmation of a
> >10,000-km range extension of *Cratena pawarshindeorum* to eastern
> Australia. (manuscript in revision)

Six specimens of *Cratena pawarshindeorum* collected from La Balsa Park,
lower Mooloolah River, Queensland, Australia (30 June 2025) were identified
using mitochondrial COI and 16S rRNA sequences. This repository holds the
alignments and tree-building outputs behind that identification, so the
analysis is fully reproducible.

Raw sequence reads/consensus sequences for the six vouchers are deposited
in GenBank (accessions PZ893201–PZ893206 for COI, PZ888488–PZ888493 for
16S; see Table 1 of the manuscript). This repository provides the
*downstream* analysis files: the alignments actually used for the
maximum-likelihood runs, the resulting trees, and the run logs.

## Contents

```
data/
  alignments/
    COI_alignment_mafft_44taxa_710bp.fasta   MAFFT alignment, COI, 44 taxa, 710 bp final matrix
    16S_alignment_mafft_30taxa_369bp.fasta   MAFFT alignment, 16S, 30 taxa, 369 bp final matrix
  trees/
    COI.raxml.bestTree / COI.raxml.support    RAxML-NG v1.1.0 ML tree + TBE support, COI (GTR+I+G4)
    16S.raxml.bestTree / 16S.raxml.support    RAxML-NG v1.1.0 ML tree + TBE support, 16S (TVM+I+G4)
  logs/
    COI.raxml.log / 16S.raxml.log             RAxML-NG run logs (model string, random seed, parameters)
analysis/
  Table2_pairwise_pdistances.csv              Pairwise uncorrected p-distances (%), both markers,
                                               computed directly from the alignments above
```

## Methods summary

- Alignments: MAFFT online service, default settings (Katoh et al., 2018)
- Model selection: ModelTest-NG via raxmlGUI 2.0 (Edler et al., 2021),
  Bayesian information criterion
- Tree search: RAxML-NG v1.1.0 (Kozlov et al., 2019), models GTR+I+G4 (COI)
  and TVM+I+G4 (16S)
- Branch support: Transfer Bootstrap Expectation (TBE), 1,000 bootstrap
  replicates (Lemoine et al., 2018)

## Citation

Please cite both the manuscript above and this dataset. Dataset DOI:
`<add the Zenodo DOI here once minted>`

## License

Data in this repository are released under CC0 1.0 (public domain
dedication) — see LICENSE.
