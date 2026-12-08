# Modern Mass-Spectrometry Proteomics Methodology: Large-Scale Protein Identification, Quantification and Targeted Analysis (Yates–Aebersold–Mann)

- Date: 2026-12-09 07:09 (Asia/Shanghai)
- Field: Chemistry (analytical chemistry / mass-spectrometry proteomics)
- Status: Open — formal statement, NOT proved

## Background

This topic follows the modern mass-spectrometry (MS) proteomics line: within a genome-derived sequence framework, proteins in a complex biological sample are digested into peptides, separated by chromatography, fragmented by tandem MS, and matched against a protein database to achieve large-scale identification; stable-isotope labeling or targeted (SRM/PRM) strategies then provide relative and absolute quantification. The line moved protein characterization from one-by-one study of individual gene products toward a systematic, quantitative measurement of the full set of proteins and their modifications in cells, tissues or biofluids, and it is a core analytical method in contemporary biomedicine, drug-target discovery and precision medicine.

A distinction is needed: the protein ionization sources themselves (electrospray ionization, ESI; matrix-assisted laser desorption/ionization, MALDI soft ionization) were already recognized in the 2002 Nobel Prize in Chemistry, awarded to Fenn and Tanaka. This topic focuses on the downstream methodology developed afterward — peptide separation, database searching, stable-isotope quantification, targeted measurement and computational workflows.

**Key figures (as of this survey, none has yet received the Nobel Prize in Chemistry):**

- **John R. Yates III**: professor and John Lytton Young Endowed Chair in the Department of Integrative Structural and Computational Biology at Scripps Research; PhD in chemistry from the University of Virginia in 1987. Lead inventor of the SEQUEST database-search algorithm, pioneer of shotgun proteomics and the multidimensional protein identification technology (MudPIT), enabling large-scale, unbiased protein identification from complex mixtures without pre-fractionation; recipient of the 2019 ASMS John B. Fenn Award for innovations advancing mass spectrometry.
- **Ruedi Aebersold**: professor emeritus at the Institute of Molecular Systems Biology (IMSB), ETH Zürich, and a co-founder of the Institute for Systems Biology (ISB) in Seattle in 2000. Introduced the isotope-coded affinity tag (ICAT) quantification strategy, later pioneering targeted proteomics (selected reaction monitoring, SRM / parallel reaction monitoring, PRM) and functional-state proteomics; recipient of the HUPO Distinguished Achievement in Proteomic Science Award (2005), the Thomson Medal Award (IMSC, 2012) and the 2020 Swiss Marcel Benoist Prize; in 2024 he shared the Dr H.P. Heineken Prize for Biochemistry and Biophysics with Mann; elected EMBO Member in 2006 and Leopoldina Member in 2014.
- **Matthias Mann**: Director of the Department of Proteomics and Signal Transduction at the Max Planck Institute of Biochemistry (Martinsried, since 2005), and from 2007 to 2025 Director of the Proteomics Program at the Novo Nordisk Foundation Center for Protein Research (CPR), University of Copenhagen; MSc in physics and mathematics from Göttingen, PhD in chemical engineering from Yale (advisor John Fenn, a 2002 Chemistry laureate). Developed the SILAC stable-isotope metabolic labeling and the MaxQuant computational platform, advancing measurement of phosphorylation and other post-translational modifications, plasma proteomics and spatial proteomics; recipient of the Louis-Jeantet Prize for Medicine (2012), the Otto Warburg Medal and the German Leibniz Prize, elected to the US National Academy of Sciences, and in 2024 he shared the Heineken Prize with Aebersold.

Representative milestone papers:

- **Eng, J. K., McCormack, A. L., & Yates, J. R. III** (1994). *An approach to correlate tandem mass spectral data of peptides with amino acid sequences in a protein database.* Journal of the American Society for Mass Spectrometry 5: 976–989, DOI 10.1016/1044-0305(94)80016-2. SEQUEST matches and scores peptide tandem mass spectra against amino acid sequences in a protein database; the foundational algorithm for large-scale protein database searching.
- **Gygi, S. P., Rist, B., Gerber, S. A., Turecek, F., Gelb, M. H., & Aebersold, R.** (1999). *Quantitative analysis of complex protein mixtures using isotope-coded affinity tags.* Nature Biotechnology 17: 994–999, DOI 10.1038/13690. The ICAT reagent: light and heavy stable-isotope labels mark cysteine peptides, and affinity enrichment together with tandem MS enables simultaneous protein identification and relative quantification in complex mixtures.
- **Ong, S.-E., Blagoev, B., Kratchmarova, I., Kristensen, D. B., Steen, H., Pandey, A., & Mann, M.** (2002). *Stable isotope labeling by amino acids in cell culture, SILAC, as a simple and accurate approach to expression proteomics.* Molecular & Cellular Proteomics 1: 376–386. SILAC labels arginine/lysine in cell culture with stable isotopes, so light and heavy peptide pairs enter the mass spectrometer; it became a high-accuracy gold-standard method for expression proteomics quantification.
- **Cox, J., & Mann, M.** (2008). *MaxQuant enables high peptide identification rates, individualized p.p.b.-range mass accuracies and proteome-wide protein quantification.* Nature Biotechnology 26: 1367–1372, DOI 10.1038/nbt.1511. The integrated MaxQuant workflow: peak detection, isotope clusters and SILAC pairs are correlated in the three-dimensional m/z–retention-time–intensity space, achieving ppb-level mass accuracy and proteome-wide quantification; one of the most widely used proteomics computational platforms.
- **Aebersold, R., & Mann, M.** (2016). *Mass-spectrometric exploration of proteome structure and function.* Nature 537: 347–355, DOI 10.1038/nature19949. A systematic review of the methodological framework and boundaries of modern proteomics for protein identification, quantification, modifications and functional-state characterization.

The research line evolved from two-dimensional gel electrophoresis and early peptide mass fingerprinting to shotgun database searching, stable-isotope quantification (ICAT/SILAC/TMT), targeted SRM/PRM and data-independent acquisition (DIA), extending to protein-complex and organelle maps, post-translational modification maps, clinical plasma proteomics and spatial proteomics. The 2026 Canada Gairdner International Award was shared by Yates, Aebersold and Mann in recognition of their collective work establishing the foundations of modern systems proteomics.

## Proposition

The open goal recorded here is not to restate established experimental conclusions, but to formalize the identification reliability, quantification consistency and reproducibility conditions of modern proteomics methodology as propositions to be checked later:

1. **Identification reliability and false discovery rate**: under a given database, digestion rule and fragmentation mode, what are the conditional relations among search score, peptide–protein inference and false discovery rate (FDR) estimation; in which ranges of sample complexity and spectral quality are protein identifications controllable in error. The formalizable open question is how protein-level FDR corresponds to peptide-level FDR under a given decoy strategy and scoring model.
2. **Quantification consistency and reproducibility**: how sample preparation, chromatography–mass-spectrometry drift and data processing affect the variance and between-group comparability of relative/absolute quantification in stable-isotope or targeted measurements; under which workflows and quality-control conditions protein abundance differences can be robustly and reproducibly detected.
3. The Topic.lean file in this repository records these propositions only as a stub; the proof goal is marked with sorry and is not a completed proof.

## Expected Contribution

- Theory: provides an analyzable methodological framework for protein database searching, quantitative labeling and targeted measurement, supporting comparative judgments on coverage, accuracy and reproducibility of different proteomics workflows.
- Applications: proteomics is used for clinical plasma/tissue protein biomarkers and disease stratification, signaling-modification maps such as phosphorylation, protein-complex and organelle composition, drug-target and resistance-mechanism research, immunology and infection, and precision medicine; targeted SRM/PRM and DIA workflows are the key links toward clinically reproducible measurement.
- Formalization: if, in Lean 4 / Mathlib, the conditional relations among searching–inference–FDR, or the propagation of quantification error and the reproducibility bounds, are later stated rigorously and proved, this can serve as a worked example of formalizing an analytical-chemistry methodological proposition.

## Limitations and Risks

- Selection nature: "likely to be awarded" is a judgment based on public visibility, citation impact and established milestones (long-term high citations, several academic honors and academy elections, the 2026 Gairdner Award, and broad adoption of the methods). It is not a prize prediction and does not claim original research produced by this repository.
- Evidence boundary: identification coverage, quantification accuracy and reproducibility depend on sample type, sample preparation, chromatography–MS instrumentation, database version and data-processing workflow; extrapolating from small-sample or single-platform results to clinical cohorts and multi-center settings has limits. This topic records a research line and propositions to be checked; it does not make an empirical judgment about any specific workflow's or clinical application's performance.
- Method controversy: search algorithms, protein-sequence inference, modification localization, DIA spectral-library construction and quantification standardization are still evolving in the literature; labeling strategies (metabolic/chemical label/label-free) and acquisition modes (DDA/DIA/targeted) each have applicable boundaries. This repository does not present any one scheme as the proved optimal workflow.
- Overlap and avoidance: the 2002 Nobel Prize in Chemistry went to Fenn (electrospray ionization) and Tanaka (MALDI soft ionization); the ionization sources are already awarded and are not listed as candidates here. The 2017 Chemistry prize was cryo-electron microscopy (structural-biology imaging, a different methodology); protein design (2024), enzyme directed evolution (2018) and CRISPR genome editing (2020) are also awarded directions and are avoided. This topic focuses on identification, quantification and targeted methodology of MS proteomics; it is distinguished from covered repositories on DNA nanotechnology, m6A RNA methylation, glycan synthesis and chaperone-mediated folding by problem setting.
- Toolchain boundary: the cloud runtime has no Lean toolchain or Mathlib cache installed; passing lake build is not guaranteed, and the sorry in Topic.lean does not mean a completed proof.

## References

1. Eng, J. K., McCormack, A. L., & Yates, J. R. III (1994). *An approach to correlate tandem mass spectral data of peptides with amino acid sequences in a protein database.* JASMS 5: 976–989 (DOI 10.1016/1044-0305(94)80016-2); PMC record. — https://pmc.ncbi.nlm.nih.gov/articles/PMC1182394/
2. Gygi, S. P., Rist, B., Gerber, S. A., Turecek, F., Gelb, M. H., & Aebersold, R. (1999). *Quantitative analysis of complex protein mixtures using isotope-coded affinity tags.* Nature Biotechnology 17: 994–999 (DOI 10.1038/13690). — https://www.nature.com/articles/nbt1099_994
3. Ong, S.-E., Blagoev, B., Kratchmarova, I., Kristensen, D. B., Steen, H., Pandey, A., & Mann, M. (2002). *Stable isotope labeling by amino acids in cell culture, SILAC...* Molecular & Cellular Proteomics 1: 376–386; PMC record. — https://pmc.ncbi.nlm.nih.gov/articles/PMC3123941/
4. Cox, J., & Mann, M. (2008). *MaxQuant enables high peptide identification rates, individualized p.p.b.-range mass accuracies and proteome-wide protein quantification.* Nature Biotechnology 26: 1367–1372 (DOI 10.1038/nbt.1511). — https://www.nature.com/articles/nbt.1511
5. Aebersold, R., & Mann, M. (2016). *Mass-spectrometric exploration of proteome structure and function.* Nature 537: 347–355 (DOI 10.1038/nature19949). — https://www.nature.com/articles/nature19949
6. Gairdner Foundation: Matthias Mann, 2026 Canada Gairdner International Award (shared by Yates / Aebersold / Mann; citation and contributions). — https://www.gairdner.org/winner/matthias-mann
7. Max Planck Institute of Biochemistry: Matthias Mann CV (education, positions and honors). — https://www.biochem.mpg.de/mann/cv
8. Scripps Research: John Yates faculty page (lead inventor of SEQUEST; 2019 ASMS Fenn Award). — https://www.scripps.edu/faculty/yates/
9. Heineken Prizes: Interview with Ruedi Aebersold & Matthias Mann (2024 Dr H.P. Heineken Prize for Biochemistry and Biophysics). — https://www.heinekenprizes.org/portfolio-items/interview-with-ruedi-aebersold-matthias-mann/

## Repository Structure

- README.md: Chinese summary (this file's Chinese counterpart).
- README.en.md: English summary, section-aligned with the Chinese version.
- Topic.lean: Lean 4 open-problem stub (namespace NobelDaily; candidateStatement and theorem candidate; sorry marks the open goal).
- lakefile.toml: Lake project configuration; defaultTargets and lean_lib are named NobelDaily.
- lean-toolchain: pinned toolchain version leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores the .lake build directory, olean/ilean intermediate files and lake-manifest.json.
- CHANGELOG.md: version changelog (bilingual).

## License

The code and documentation in this repository are licensed under Apache-2.0; the works and papers listed in the References section remain the copyright of their respective authors and publishers.
