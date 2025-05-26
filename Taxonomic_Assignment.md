# Step 03 – Taxonomic Assignment

This step assigns taxonomy to Exact Sequence Variants (ESVs) using multiple methods, including BLAST against the NCBI nt database or any reference sequence database, and comparison of results across methods.

---

## 03a_TaxoAssign_TidyESV

**Purpose:**  
Prepare a tidy table of ESVs and their sequences to be used for taxonomic assignment.

**Main Output:**

`02_Results/03_TaxoAssign/ESV.taxo.ALL.csv`  
A long-format table containing:
- ESV identifiers  
- DNA sequences  
- Read counts per sample  
- Locus information  

---

## 03b_TaxoAssign (3 scripts available)

**Purpose:**  
Assign taxonomy using on of the three script available:

1. The script **03b_TaxoAssign_Blast.R** performs basic blast assignments using NCBI-nt (Genbank) database using both Top Hit and Lowest Common Ancestor (LCA) strategies at multiple identity thresholds (95%, 97%, 99%).

2. The script **03b_TaxoAssign_Blast_local.R** performs blast assignments using local reference sequences using both Top Hit and Lowest Common Ancestor (LCA) strategies at multiple identity thresholds (95%, 97%, 99%).

3. The script **03b_TaxoAssign_RDP.R** within *01_Code* folder performs basic RDP assignments using a pre-trained dataset. 

You can choose to run one or more assignment methods. 

**Main Outputs:**

`02_Results/03_TaxoAssign/01_Blast_nt/`
- `TopHit.<threshold>.<locus>.csv` and `LCA.<threshold>.<locus>.csv`: Assignment results per method and threshold  
- `RES.all.ncbi.csv`: Combined results for all loci and thresholds  
- `RES.all.ncbi.wSamples.csv`: Results joined with ESV metadata  
- `Comparison_Blast.png`: Visualization comparing taxonomic assignments across methods and thresholds  
- `TaxoAssign_Blast.log`: Log file with software versions and parameters  

---

## 03c_TaxoAssign_CompareResults

**Purpose:**  
Compare all taxonomic assignment methods and generate a final consensus assignment by combining two preferred methods.

**Main Outputs:**

- `02_Results/03_TaxoAssign/Assignements.ALL.csv`  
  All raw assignment results from all methods  
- `Assignements.Final.csv`  
  Final consensus assignment combining two methods  
- `Comparison_ALL_nESV.png`  
  Heatmap of species detected per method and threshold  
- `Comparison_ALL_nLoci.png`  
  Number of loci supporting each species  
- `Comparison_Final_nESV.png`  
  Final comparison of species detected by each method  
