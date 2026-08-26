# Differential expression analysis with HTSeq & DEseq2

## Method 
I used HTSeq to generate counts.txt for each sample, which I then used to perform differential expression analysis with DESeq2 in R. The R code is [here](https://github.com/Narsil2/Genome-Analysis-Project/tree/master/Genome_Analysis/scripts/08-DESeq). The script used to generate the counts is as follows:

```bash

module load HTSeq

for file in ~/Genome_Analysis/outputs/06-alignment/BH/*.sorted.bam
do
    base=$(basename "$file" .sorted.bam)

    htseq-count -f bam -r pos -i ID -s yes -t CDS \
    "$file" ~/Genome_Analysis/outputs/03-annotation/cleaned.gff \
    > ~/Genome_Analysis/outputs/07-counts/BH/${base}_counts.txt
done

for file in ~/Genome_Analysis/outputs/06-alignment/Serum/*.sorted.bam
do

    base=$(basename "$file" .sorted.bam)

    htseq-count -f bam -r pos -i ID -s yes -t CDS \
    "$file" ~/Genome_Analysis/outputs/03-annotation/cleaned.gff \
    > ~/Genome_Analysis/outputs/07-counts/Serum/${base}_counts.txt
done
```

## Result
![alt](https://github.com/Narsil2/Genome-Analysis-Project/blob/master/Genome_Analysis/outputs/08-DESeq/plots/ma_plot.png) <br>
MA plot

![alt](https://github.com/Narsil2/Genome-Analysis-Project/blob/master/Genome_Analysis/outputs/08-DESeq/plots/annotated_volcano_plot.png) <br>
Volcano plot

Upregulated genes in Serum
| baseMean    | log2FoldChange | lfcSE       | stat        | pvalue    | padj      | gene_id        | locus_tag      | feature_type | gene_symbol | product                                                  | EC_number | COG     | display_name | plot_label               | classification |
|-------------|----------------|-------------|-------------|-----------|-----------|----------------|----------------|--------------|-------------|----------------------------------------------------------|-----------|---------|--------------|--------------------------|----------------|
| 3661.196864 | 9.349949799    | 0.248734027 | 37.59015167 | 0.00E+00  | 5.34E-308 | AENJPLPP_00588 | AENJPLPP_00588 | CDS          | purS        | Phosphoribosylformylglycinamidine synthase subunit PurS  | 6.3.5.3   | COG1828 | purS         | purS<br>(AENJPLPP_00588) | Up in serum    |
| 15776.05514 | 9.160367445    | 0.504406141 | 18.16069771 | 1.06E-73  | 4.90E-73  | AENJPLPP_00587 | AENJPLPP_00587 | CDS          | purQ        | Phosphoribosylformylglycinamidine synthase subunit PurQ  | 6.3.5.3   | COG0047 | purQ         | purQ<br>(AENJPLPP_00587) | Up in serum    |
| 18940.01554 | 8.99458824     | 0.390936079 | 23.00782331 | 3.89E-117 | 2.53E-116 | AENJPLPP_00589 | AENJPLPP_00589 | CDS          | purC        | Phosphoribosylaminoimidazole-succinocarboxamide synthase | 6.3.2.6   | COG0152 | purC         | purC<br>(AENJPLPP_00589) | Up in serum    |
| 56111.1397  | 8.910571134    | 0.418395801 | 21.29698985 | 1.21E-100 | 7.01E-100 | AENJPLPP_00586 | AENJPLPP_00586 | CDS          | purL        | Phosphoribosylformylglycinamidine synthase subunit PurL  | 6.3.5.3   | COG0046 | purL         | purL<br>(AENJPLPP_00586) | Up in serum    |
| 25278.01636 | 8.781248953    | 0.322857246 | 27.19854998 | 6.76E-163 | 5.66E-162 | AENJPLPP_00585 | AENJPLPP_00585 | CDS          | purF        | Amidophosphoribosyltransferase                           | 2.4.2.14  |         | purF         | purF<br>(AENJPLPP_00585) | Up in serum    |
| 23576.95994 | 8.389353691    | 0.246556051 | 34.02615209 | 9.15E-254 | 1.24E-252 | AENJPLPP_00584 | AENJPLPP_00584 | CDS          | purM        | Phosphoribosylformylglycinamidine cyclo-ligase           | 6.3.3.1   | COG0150 | purM         | purM<br>(AENJPLPP_00584) | Up in serum    |
| 33334.84877 | 8.313467032    | 0.297827311 | 27.91371615 | 1.82E-171 | 1.59E-170 | AENJPLPP_00582 | AENJPLPP_00582 | CDS          | purH        | Bifunctional purine biosynthesis protein PurH            |           |         | purH         | purH<br>(AENJPLPP_00582) | Up in serum    |
| 39088.53882 | 8.283628792    | 0.278130796 | 29.78321319 | 6.45E-195 | 6.56E-194 | AENJPLPP_00581 | AENJPLPP_00581 | CDS          | purD        | Phosphoribosylamine--glycine ligase                      | 6.3.4.13  | COG0151 | purD         | purD<br>(AENJPLPP_00581) | Up in serum    |
| 7811.816549 | 8.063523959    | 0.228814964 | 35.24036984 | 4.82E-272 | 6.92E-271 | AENJPLPP_00583 | AENJPLPP_00583 | CDS          | purN        | Phosphoribosylglycinamide formyltransferase              | 2.1.2.2   |         | purN         | purN<br>(AENJPLPP_00583) | Up in serum    |

## Discussion (Biological Interpretation)

From the differential expression analysis, I can see that the most upregulated genes in Serum are variants of the pur gene. This is the same as the genes found in the study by Zhang et al. The pur family codes for the synthesis of nucleotides required for DNA and RNA production. E.faecium must be undergoing a metabolic adjustment to survive in the nutrient deficient serum conditions. The upregulation of purine biosynthesis genes means the bacterium is adapting for an increased nucleotide demand. Other genes related to Glucose uptake and stress were also upregulated.

The most downregulated gene was lacC1 which is involved in lactose catabolism. This shows that E.faecium changes from relying on lactose to other sources in serum, supporting the theory that there is a change in metabolic activity.

I have replicated most of the findings by Zhang et al., with differences attributable to differences in the software tools used for the analysis.