# MLI metabar pipeline

Welcome to the MLI metabar pipeline documentation. This wiki provides detailed information about each step of the pipeline, including the outputs generated at each stage.

## Steps in the Pipeline

1. [Step 02 – Processing RAW Multiplexed Data](02_Process_RAW_Multiplexed.md)
   - This step processes raw demultiplexed eDNA sequencing data where loci are multiplexed. It includes quality control, adapter trimming, filtering, error modeling, denoising, chimera removal, and ESV generation using the DADA2 pipeline.


2. [Step 03 – Taxonomic Assignment](03_Taxonomic_Assignment.md)
   - This step assigns taxonomy to Exact Sequence Variants (ESVs) using multiple methods, including BLAST against the NCBI nt database, and compares results to generate a final consensus assignment.

More steps will be added as the documentation is completed.

## About the Pipeline

The eDNA Analysis Pipeline is designed to process environmental DNA (eDNA) sequencing data. It uses the DADA2 pipeline for quality control, error modeling, and denoising, and generates Exact Sequence Variants (ESVs) for downstream analysis.

## Contact

For questions or further information, please contact the pipeline maintainer.

---
