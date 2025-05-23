# Step 04 – ESV Table Correction

This step performs quality control and correction of Exact Sequence Variant (ESV) tables using the `metabaR` package. It includes filtering based on tag-jump thresholds, contaminant detection, exclusion of undesired taxa, and classification of MOTUs and PCRs. The goal is to produce cleaned and curated ESV tables for downstream ecological analysis.

All outputs are saved under `02_Results/04_ESVtable_correction/` or `00_Data/04_ESVcorrected/`.

## Main Processes

### Data Preparation
- Loads raw ESV tables and DNA sequences.
- Converts data into `metabarlist` objects (reads, MOTUs, PCRs, samples).
- Loads taxonomic assignments and metadata.

### Tag-Jump Filtering
- Applies multiple tag-jump thresholds to identify optimal filtering.
- Generates diagnostic plots:
  - `00_tagjump.threshold_<locus>.png`
  - `00_tagjump.threshold.control_<locus>.png`
  - `00_tagjump.plate_<locus>.png`
- Outputs:
  - `ESVtab_Stats_postTagjump_<locus>.csv`
  - `00_tagjump.threshold.control_<locus>.csv`

### Sequencing Depth Filtering
- Flags PCRs with low sequencing depth.
- Generates histograms:
  - `02_depth_<locus>.png`
  - `02_depth_byProject_<locus>.png`

### Contaminant Detection
- Identifies contaminants using `contaslayer`.
- Outputs:
  - `03_conta_<locus>_<subgroup>.csv`
  - `03_conta_<locus>_Overall.csv`
  - `03_plate_conta_<locus>.png`

### Exclusion of Undesired Taxa
- Flags MOTUs based on a user-defined exclusion list.
- Outputs:
  - `03_exclude.taxa_<locus>_<subgroup>.csv`
  - `03_exclude.taxa_<locus>_Overall.csv`

### MOTUs in Controls
- Flags MOTUs detected in negative controls.
- Outputs:
  - `03_detected.controls_<locus>_<subgroup>.csv`
  - `03_detected.controls_<locus>_Overall.csv`

### High Contaminant Proportion Samples
- Identifies samples with >10% reads flagged as contaminants.
- Outputs:
  - `04_conta.prop_<locus>_<subgroup>.png`
  - `04_conta.prop_<locus>_ALL.png`

### Artefact Classification
- Classifies MOTUs and PCRs into categories:
  - Good MOTU
  - Contaminant (included/excluded taxa)
  - Detected in controls
  - Low sequencing depth
- Outputs:
  - `05_Artefact_MOTUs_<locus>_<subgroup>.csv`
  - `05_Artefact_PCRs_<locus>_<subgroup>.csv`
  - `05_Artefact_MOTUs_original_<locus>_<subgroup>.png`
  - `05_Artefact_MOTUs_tagjump_<locus>_<subgroup>.png`
  - `05_Artefact_PCRs_original_<locus>_<subgroup>.png`
  - `05_Artefact_PCRs_tagjump_<locus>_<subgroup>.png`

### Final Correction and Export
- Applies all selected filters (tag-jump, contaminants, taxa, PCRs).
- Generates final summary and visualizations:
  - `06_summary.postcorrection_<locus>_<subgroup>.png`
  - `06_overall.postcorrection_<locus>_<subgroup>.png`
  - `06_overall.original_<locus>_<subgroup>.png`
- Final corrected data exports:
  - `ESVtab.corrected_<locus>_<subgroup>.csv`
  - `Samples.Metabarinfo.corrected_<locus>_<subgroup>.csv`
  - `MOTUs.Metabarinfo.corrected_<locus>_<subgroup>.csv`
  - `ESVtab.raw_<locus>_<subgroup>.csv`
  - `Samples.Metabarinfo.raw_<locus>_<subgroup>.csv`
  - `MOTUs.Metabarinfo.raw_<locus>_<subgroup>.csv`
  - `ESVtab.postTagjump_<locus>_<subgroup>.csv`
  - `Samples.Metabarinfo.postTagjump_<locus>_<subgroup>.csv`
  - `MOTUs.Metabarinfo.postTagjump_<locus>_<subgroup>.csv`


