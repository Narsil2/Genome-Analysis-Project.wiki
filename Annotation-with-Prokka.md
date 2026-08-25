# Annotation with Prokka
## Method

I used the following command to run Prokka for structural and functional annotation:

```bash
prokka --outdir ~/Genome_Analysis/outputs/03-annotation/ --prefix E.faecium-annotation \
	~/Genome_Analysis/outputs/01-genome-assembly/E.faecium.contigs.fasta
```

## Result

Summary of the results from _E.faecium-annotation.txt_: 
```
contigs: 11 
bases: 3167640 
CDS: 3132 
tRNA: 85 
tmRNA: 1 
```
.gff file:
```
##gff-version 3
##sequence-region tig00000001 1 2775948
##sequence-region tig00000002 1 218566
##sequence-region tig00000003 1 30073
##sequence-region tig00000004 1 14734
##sequence-region tig00000005 1 40013
##sequence-region tig00000006 1 14068
##sequence-region tig00000007 1 15959
##sequence-region tig00000009 1 24832
##sequence-region tig00000010 1 10951
##sequence-region tig00000011 1 15454
##sequence-region tig00000012 1 7042
tig00000001	Prodigal:002006	CDS	233	811	.	-	0	ID=ALELCLJE_00001;Name=licC_1;db_xref=COG:COG1455;gene=licC_1;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:P46317;locus_tag=ALELCLJE_00001;product=Lichenan permease IIC component
tig00000001	Prodigal:002006	CDS	808	1533	.	-	0	ID=ALELCLJE_00002;Name=licC_2;db_xref=COG:COG1455;gene=licC_2;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:P46317;locus_tag=ALELCLJE_00002;product=Lichenan permease IIC component
tig00000001	Prodigal:002006	CDS	1825	2283	.	-	0	ID=ALELCLJE_00003;eC_number=2.7.1.199;Name=ptsG_1;gene=ptsG_1;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:Q7A807;locus_tag=ALELCLJE_00003;product=PTS system glucose-specific EIICBA component
tig00000001	Prodigal:002006	CDS	2296	3624	.	-	0	ID=ALELCLJE_00004;eC_number=3.2.1.122;Name=malH_1;db_xref=COG:COG1486;gene=malH_1;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:Q97LM4;locus_tag=ALELCLJE_00004;product=Maltose-6'-phosphate glucosidase MalH
tig00000001	Prodigal:002006	CDS	3638	5050	.	-	0	ID=ALELCLJE_00005;Name=gamP_1;db_xref=COG:COG2190;gene=gamP_1;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:P39816;locus_tag=ALELCLJE_00005;product=Putative PTS system glucosamine-specific EIICBA component
tig00000001	Prodigal:002006	CDS	5067	5831	.	-	0	ID=ALELCLJE_00006;eC_number=3.5.1.-;db_xref=COG:COG3394;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:P59745;locus_tag=ALELCLJE_00006;product=Carbohydrate deacetylase
tig00000001	Prodigal:002006	CDS	5935	6810	.	-	0	ID=ALELCLJE_00007;Name=licT_1;db_xref=COG:COG3711;gene=licT_1;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:P39805;locus_tag=ALELCLJE_00007;product=Transcription antiterminator LicT
tig00000001	Aragorn:001002	tRNA	7064	7150	.	-	.	ID=ALELCLJE_00008;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00008;product=tRNA-Leu(caa)
tig00000001	Aragorn:001002	tRNA	7166	7239	.	-	.	ID=ALELCLJE_00009;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00009;product=tRNA-Gln(ttg)
tig00000001	Aragorn:001002	tRNA	7247	7320	.	-	.	ID=ALELCLJE_00010;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00010;product=tRNA-His(gtg)
tig00000001	Aragorn:001002	tRNA	7381	7467	.	-	.	ID=ALELCLJE_00011;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00011;product=tRNA-Leu(caa)
tig00000001	Aragorn:001002	tRNA	7487	7557	.	-	.	ID=ALELCLJE_00012;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00012;product=tRNA-Cys(gca)
tig00000001	Aragorn:001002	tRNA	7602	7675	.	-	.	ID=ALELCLJE_00013;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00013;product=tRNA-Gln(ttg)
tig00000001	Aragorn:001002	tRNA	7685	7758	.	-	.	ID=ALELCLJE_00014;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00014;product=tRNA-His(gtg)
tig00000001	Aragorn:001002	tRNA	7761	7834	.	-	.	ID=ALELCLJE_00015;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00015;product=tRNA-Trp(cca)
tig00000001	Aragorn:001002	tRNA	7840	7922	.	-	.	ID=ALELCLJE_00016;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00016;product=tRNA-Tyr(gta)
tig00000001	Aragorn:001002	tRNA	7923	7998	.	-	.	ID=ALELCLJE_00017;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00017;product=tRNA-Phe(gaa)
tig00000001	Aragorn:001002	tRNA	8032	8107	.	-	.	ID=ALELCLJE_00018;inference=COORDINATES:profile:Aragorn:001002;locus_tag=ALELCLJE_00018;product=tRNA-Asp(gtc)
```
## Discussion
From the summary of the annotation, we can see that the number of bases ~3.16 Mb is similar to 3.2Mb of the [reference genome](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_001750885.1/). The number of CDS (3,135) is slightly higher than the reference (3,093), possibly because of the plasmid contigs. I consider this to be a useful annotation for downstream analysis.