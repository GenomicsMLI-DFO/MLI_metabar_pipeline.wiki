# MLI metabar pipeline

Welcome to the MLI metabar pipeline documentation. This wiki provides detailed information about each step of the pipeline, including the outputs generated at each stage.

## About the Pipeline

The eDNA Analysis Pipeline is designed to process environmental DNA (eDNA) sequencing data. The pipeline is modular and structured into sequential steps, each responsible for a specific part of the data processing workflow:

- **Step 01** renames the sequencing files to be properly handled by the pipeline. 
- **Step 02** handles raw data processing and ESV generation. It uses the DADA2 pipeline for quality control, error modeling, and denoising, and generates Exact Sequence Variants (ESVs) for downstream analysis. 
- **Step 03** performs taxonomic assignment using multiple methods (e.g., BLAST combined with a Top Hit or LCA approach).
- **Step 04** applies quality filters, detects contaminants, excludes undesired taxa, and classifies MOTUs and PCRs using the `metabaR` package.

Each step produces standardized outputs and visual diagnostics to support 

## Steps in the Pipeline

### [Step 02 – Processing RAW Data](Process_RAW)
   This step processes raw demultiplexed eDNA sequencing data where loci are multiplexed. It includes quality control, adapter trimming, filtering, error modeling, denoising, chimera removal, and ESV generation using the DADA2 pipeline.


### [Step 03 – Taxonomic Assignment](Taxonomic_Assignment)
   This step assigns taxonomy to Exact Sequence Variants (ESVs) using multiple methods, including BLAST against the NCBI nt database, and compares results to generate a final consensus assignment.


### [Step 04 – ESV Table Correction](ESV_Table_Correction)
This step performs quality control and correction of ESV tables using the `metabaR` package. It includes tag-jump filtering, contaminant detection, exclusion of undesired taxa, and classification of MOTUs and PCRs. Final outputs include raw, post-tagjump, and fully corrected ESV tables and metadata.


## Contact

For questions or further information, please contact the pipeline maintainer.

---
