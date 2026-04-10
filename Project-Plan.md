# Project Plan
## Basic analyses
### Genome assembly and annotation 
Input - PacBio raw sequencing reads
|  | Step | Checkpoint |
|--|------------|------------|
|1| Assembly with Canu | 15/04/2026 |
|2| Assembly evaluation with Quast | 20/04/2026|
|3| Annotation with Prokka | 24/04/2026|
|4| Synteny comparison using Blast | 28/04/2026 |
|5| Visualisation with Artemis Comparison Tool | 28/04/2026 |
 
Output - Assembled and annotated genome plus visualisation for synteny comparison with closely related genome

### RNAseq analysis
Input - Raw RNA sequencing reads
|  | Step | Checkpoint |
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