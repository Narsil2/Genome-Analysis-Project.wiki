# Aim
This study aims to replicate and compare results with the article ['RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum - Zhang et al. (2017)'](https://pubmed.ncbi.nlm.nih.gov/29162049/). In this study, I will perform genome assembly and differential expression analysis of RNA to make biological and technical interpretations and compare them with the original study. Specific steps, software to be used, and timeline can be found below.

I will assemble the genome of E.faecium and evaluate it. I will also analyse how E.faecium survives in human serum by comparing RNA-seq expression in human serum and rich medium. Additionally, I will try to identify the genes that contribute to antibiotic resistance in the species.

# Paper overview

# Project Plan
## Basic analyses
### Genome assembly and annotation 
Input - PacBio raw sequencing reads
|  | Process & Software | Checkpoint |
|--|------------|------------|
|1| Assembly with Canu | 15/04/2026 |
|2| Assembly evaluation with Quast | 20/04/2026|
|3| Annotation with Prokka | 24/04/2026|
|4| Synteny comparison using Blast | 28/04/2026 |
|5| Visualisation with Artemis Comparison Tool | 28/04/2026 |
 
Output - Assembled and annotated genome plus visualisation for synteny comparison with closely related genome

### RNAseq analysis
Input - Raw RNA sequencing reads
|  | Process & Software | Checkpoint |
|--|------------|------------|
|1| Quality control with FastQC | 07/05/2025|
|2| Trimming with Trimmomatic | 07/05/2025|
|3| Alignment with BWA | 11/05/2025|
|4| Diff exp - htseq, DESeq2| 14/05/2025|

Output - Differentially expressed genes between rich medium and human serum

## Extra analyses
1. DNA assembly from Illumina and Nanopore reads with Spades - 17/05/2026
2. Assembly evaluation with BUSCO and MUMmerplot -  18/05/2026
3. Plasmid/antibiotic resistance (clarify doubt)

Others:
Wiki - 22/05/2026
Presentation - 26/05/2025

## Potential bottlenecks
Canu and HTSeq is expected to run for a long time. There is also possibility that I might run out of storage or compute resources in Uppmax.

## Data Organisation
I will use the raw files from the shared project folder in Uppmax. The code and the output files will be stored in my account on Uppmax (Max 32Gb) and the code will also be pushed to the GitHub repo. I will stick to the recommended data management plan suggested in the study manual (numbered subfolders with clear separation between data and code). 

<img width="357" height="740" alt="image" src="https://github.com/user-attachments/assets/c1c66d61-ecd1-48be-8776-7d6455b9460e" />
