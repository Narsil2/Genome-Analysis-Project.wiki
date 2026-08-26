# Trimming with Trimmomatic & Quality control with FastQC

## Method

I used the trimmed data provided in the dataset for FastQC, but I still used Trimmomatic as an exercise. 
The following script was used to make the FastQC reports for the trimmed fastq.gz files:

```bash
module load FastQC

fastqc -o ~/Genome_Analysis/outputs/05-fastqc/BH/ ~/Genome_Analysis/raw_data/transcriptomics_data/RNA-Seq_BH/raw/*.fastq.gz

fastqc -o ~/Genome_Analysis/outputs/05-fastqc/serum/ ~/Genome_Analysis/raw_data/transcriptomics_data/RNA-Seq_Serum/raw/*.fastq.gz
```
I also used a similar script to generate FastQC reports for the raw files.

## Result
The reports for the trimmed data can be found [here](https://github.com/Narsil2/Genome-Analysis-Project/tree/master/Genome_Analysis/outputs/05-fastqc/trimmed). The reports for the raw files can be found [here](https://github.com/Narsil2/Genome-Analysis-Project/tree/master/Genome_Analysis/outputs/05-fastqc).

<img width="356" height="666" alt="image" src="https://github.com/user-attachments/assets/e477eb80-e37a-4e37-b269-f37ac7cb969a" /> <br>
 Most report summaries looked like this

## Discussion
Most FastQC criteria passed, and some had warnings. However, Sequence duplication levels and Overrepresented sequences failed in both serum and rich medium samples. This can be explained by the fact that some highly expressed transcripts dominate the library, and this is expected from RNAseq data and does not mean there is a problem with the data or the computational pipeline.  