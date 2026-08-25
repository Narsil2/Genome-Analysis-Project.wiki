# Annotation with Prokka
## Method

I used the following command to run Prokka

```bash
prokka --outdir ~/Genome_Analysis/outputs/03-annotation/ --prefix E.faecium-annotation \
	~/Genome_Analysis/outputs/01-genome-assembly/E.faecium.contigs.fasta
```

## Result

Summary of the results from _E.faecium-annotation.txt_: 

contigs: 11 <br>
bases: 3167640 <br>
CDS: 3132 <br>
tRNA: 85 <br>
tmRNA: 1 <br>

