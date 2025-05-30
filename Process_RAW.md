
# Step 02 – Processing RAW Data

This step processes raw eDNA sequencing data where **loci are multiplexed or not**. It includes quality control, adapter trimming, filtering, error modeling, denoising, chimera removal, and ESV generation using the **DADA2** pipeline.

- Use the file **`02_Process_RAW.R`** within `01_Code folder` to transform raw reads into an ESV table on demultiplexed data.

  OR

- Use the file **`02_Process_RAW_Multiplexed.R`** within **`01_Code folder`** to transform raw reads into an ESV table on multiplexed data (same sample but at different loci).

## Main Steps and Outputs

All outputs are saved under the `02_Results/` and `00_Data/` directories.

### Quality Control Reports
- **`02_Results/01_FastQC/01_Raw/`**  
  FastQC reports on raw reads.
- **`02_Results/01_FastQC/02_Cutadapt/`**  
  FastQC reports after adapter trimming.
- **`02_Results/01_FastQC/03_Dada2/`**  
  FastQC reports after DADA2 filtering.
- **`multiqc_report.html`** (in each folder)  
  Aggregated quality reports.

### Demultiplexing and Adapter Trimming (Fastp, Cutadapt)
- **`00_Data/01c_Raw_Fastq/`**  
  Fastp processed FASTQ files.
- **`00_Data/02a_Cutadapt/`**  
  Demultiplex and Trimmed FASTQ files.
- **`02_Results/02_Filtrations/Cutadapt_Stats_Nreads.csv`**  
  Read counts before and after adapter removal.
- **`Cutadapt_filt.png`**  
  Log-scale plot of read counts per sample and locus.
- **`Cutadapt_prop_multiplex.png`**  
  Proportion of reads retained after trimming.

### DADA2 Filtering
- **`00_Data/02b_Filtered_dada2/`**  
  Filtered FASTQ files.
- **`Dada2Filt_Stats_Nreads.csv`**  
  Read counts before and after DADA2 filtering.
- **`DADA2_filt.png`**  
  Visualization of read retention per sample and locus.

### Error Rate Estimation
- **`00_Data/03a_ErrorRate_dada2/ErrorsRate.<locus>.pdf`**  
  Error rate plots for each locus.
- **`err.F.<locus>.Rdata`, `err.R.<locus>.Rdata`**  
  Saved error models for forward and reverse reads.

### Sequence Table, ESV Length Filtration and Chimera Removal
- **`00_Data/03b_SeqTab_dada2/seqtab.raw.<locus>.Rdata`**  
  Raw sequence table produced by dada2.
- **`00_Data/03b_SeqTab_dada2/seqtab.length.<locus>.Rdata`**  
  Sequence table after ESV length filtration
- **`00_Data/03b_SeqTab_dada2/ESVtab.noCHIM.<locus>.Rdata`**  
  Sequence table after chimera removal.
- **`ESVtab_Stats_Nreads.csv`**  
  Read counts before and after ESV length filtration and chimera removal.
- **`ESV_length_filt.png`**  
  Distribution of ESV lengths before filtration.
- **`Nreads_filt.png`**  
  Visualization of read retention across steps.

### ESV Summary
- **`ESVtab_Stats_NESV.csv`**  
  Number of ESVs per sample before and after chimera removal.
- **`ESV_filt.png`**  
  Visualization of ESV counts per sample and locus.
- **`00_Data/03c_ESV/ESV.<locus>.fasta`**  
  Final ESV sequences in FASTA format.
- **`ESV_length.png`**  
  Distribution of ESV lengths and read counts.

### Log File
- **`00_Data/03c_ESV/Process_RAW.log`**  
  Log of the pipeline execution, including software versions and parameters.
