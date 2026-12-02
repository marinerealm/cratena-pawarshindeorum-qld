# Molecular data for *Cratena pawarshindeorum* — Queensland, Australia record

Supporting data for:

> Mishra, A.K., Cobb, G., Shimpi, G.G., Apte, D. Molecular confirmation of a
> >10,000-km range extension of *Cratena pawarshindeorum* to eastern
> Australia. (manuscript in revision)

Six specimens of *Cratena pawarshindeorum* collected from La Balsa Park,
lower Mooloolah River, Queensland, Australia (30 June 2025) were identified
using mitochondrial COI and 16S rRNA sequences. This repository holds the
alignments, tree-building outputs and run logs behind that identification,
so the analysis can be checked and reproduced.

The newly generated sequences for the six vouchers are deposited in GenBank
(accessions are listed in Table 1 of the manuscript). This repository
provides the downstream analysis files only.

## Contents

```
data/
  alignments/
    COI_alignment_mafft_44taxa_710bp.fasta    MAFFT alignment, COI, 44 taxa, 710 bp
    16S_alignment_mafft_30taxa_369bp.fasta    MAFFT alignment, 16S, 30 taxa, 369 bp
  trees/
    COI.raxml.bestTree.tre                    Best-scoring ML tree, COI (GTR+I+G4)
    COI.raxml.support.tre                     Same tree with TBE support values, COI
    16S.raxml.bestTree.tre                    Best-scoring ML tree, 16S (TVM+I+G4)
    16S.raxml.support.tre                     Same tree with TBE support values, 16S
  logs/
    COI.raxml.log.txt                         RAxML-NG run log, COI
    16S.raxml.log.txt                         RAxML-NG run log, 16S
    ModelTest_COI_output.log                  ModelTest-NG model selection, COI
    ModelTest_16S_output.log                  ModelTest-NG model selection, 16S
analysis/
  Table2_pairwise_pdistances.csv              Pairwise uncorrected p-distances (%), both
                                              markers, computed from the alignments above
```

## Methods summary

- Alignment: MAFFT online service, default settings (Katoh et al., 2018)
- Model selection: ModelTest-NG via raxmlGUI 2.0 (Edler et al., 2021),
  Bayesian information criterion
- Tree search: RAxML-NG v1.1.0 (Kozlov et al., 2019); GTR+I+G4 for COI,
  TVM+I+G4 for 16S
- Branch support: Transfer Bootstrap Expectation (TBE) from 1,000 bootstrap
  replicates (Lemoine et al., 2018); random seeds are recorded in the
  RAxML-NG logs

## Citation

Please cite the manuscript above together with this dataset.
Dataset DOI: `<add the Zenodo DOI here once minted>`

## License

CC0 1.0 Universal (public domain dedication) — see LICENSE.
