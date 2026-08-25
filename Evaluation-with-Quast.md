# Evaluation with Quast

## Method

I used QUAST to evaluate the assembly against a reference genome downloaded from NCBI.
```bash
python /sw/arch/eb/software/QUAST/5.3.0-gfbf-2024a/bin/quast ~/Genome_Anlaysis/outputs/01-genome-assembly/E.faecium.contigs.fasta \
	-r /home/yogesh22/Genome_Anlaysis/reference-genome/GCF_009734005.1_ASM973400v2_genomic.fna 
```

## Result 

The full results can be found in [results.pdf](https://github.com/Narsil2/Genome-Analysis-Project/blob/master/Genome_Analysis/outputs/02-assembly-evaluation/quast_results/results_2026_04_24_10_17_56/report.pdf)

<img width="671" height="795" alt="image" src="https://github.com/user-attachments/assets/de6c1334-9819-474d-8f3d-5a7bb10e9a59" />

<img width="377" height="581" alt="image" src="https://github.com/user-attachments/assets/c5353bef-a33c-4e9d-a2b4-d73021281fe7" />

## Discussion

The assembly is contiguous, and the quality metrics look good. The N50 is equal to the largest contig, and that is similar to the genome size of E.faecium (2.8Mb). So, the largest contig is 50% of the total assembly, and it is most likely the entire chromosome of E.faecium and the rest being plasmids. This means the assembly is of good quality.