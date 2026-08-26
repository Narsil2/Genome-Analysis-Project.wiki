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


