# Synteny analysis with MUMmerplot

## Method
I found a reference genome by doing a BLAST search of the assembled genome. The following script was used to generate MUMmerplot:
```bash
module load MUMmer

nucmer E.faecium-strainVRE095.fasta E.faecium.contigs.fasta

mummerplot --png --layout -p mummerplot out.delta
```
## Result
![MUMmer dotplot](https://github.com/Narsil2/Genome-Analysis-Project/blob/master/Genome_Analysis/outputs/04-homology/mummerplot.png) <br>
MUMmer dotplot comparing the E.faecium assembly I performed and E.faecium VRE095

## Discussion
We can see the conserved regions in the plot as the lines made by the points. The regions align, but some show inversion. Overall, the regions are conserved between the two strains.