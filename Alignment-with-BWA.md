# Alignment with BWA

## Method
I used bwa mem to align the reads to the contigs and converted them to a sorted BAM with the following script:
```bash
module load BWA
module load SAMtools

# Reference 
REF=~/Genome_Analysis/reference-genome/*.fna
PREFIX=Efaecium


# bwa index -p $PREFIX $REF

# --- BH samples ---
for r1 in ~/Genome_Analysis/raw_data/transcriptomics_data/RNA-Seq_BH/trimmed/*_paired_*_pass_1.fastq.gz
do
    r2=${r1/_pass_1/_pass_2}
    base=$(basename "${r1%%_pass_1.fastq.gz}")

    bwa mem -t 4 $PREFIX "$r1" "$r2" | \
    samtools view -bS | \
    samtools sort -o ~/Genome_Analysis/outputs/06-alignment/BH/${base}.sorted.bam
done


# --- Serum samples ---
for r1 in ~/Genome_Analysis/raw_data/transcriptomics_data/RNA-Seq_Serum/trimmed/*_paired_*_pass_1.fastq.gz
do
    r2=${r1/_pass_1/_pass_2}
    base=$(basename "${r1%%_pass_1.fastq.gz}")

    bwa mem -t 4 $PREFIX "$r1" "$r2" | \
    samtools view -bS | \
    samtools sort -o ~/Genome_Analysis/outputs/06-alignment/Serum/${base}.sorted.bam
done
```
## Result

Summaries of all BAM files can be found [here](https://github.com/Narsil2/Genome-Analysis-Project/tree/master/Genome_Analysis/outputs/06-alignment). The following is one of the summaries:

```
27541337 + 0 in total (QC-passed reads + QC-failed reads)
27513752 + 0 primary
0 + 0 secondary
27585 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
26485765 + 0 mapped (96.17% : N/A)
26458180 + 0 primary mapped (96.16% : N/A)
27513752 + 0 paired in sequencing
13756876 + 0 read1
13756876 + 0 read2
25957136 + 0 properly paired (94.34% : N/A)
26450418 + 0 with itself and mate mapped
7762 + 0 singletons (0.03% : N/A)
632 + 0 with mate mapped to a different chr
176 + 0 with mate mapped to a different chr (mapQ>=5)
```
## Discussion
More than 94% of the reads were mapped in all samples. There are also no duplicates, indicating a good result.
