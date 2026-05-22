# Assembly with Canu

## Method
I used the following command to run canu and chose 4m as the genome size because E.faecium's genome size is <3m according to the paper. I made it a bit longer than 3 to be safe.
``` bash
canu \
	-p E.faecium \
	genomeSize=4m \
	useGrid=false \
	-pacbio-raw /home/yogesh22/Genome_Anlaysis/raw_data/genomics_data/PacBio/*.fastq.gz 1>canu-assembly.stdout 2>canu-assembly.stderr
```
## Result
```terminal
[yogesh22@pelle1 01-genome-assembly]$ grep ">" E.faecium.contigs.fasta 
>tig00000001 len=2775132 reads=12203 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=4950-2769871
>tig00000002 len=216000 reads=676 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-216000
>tig00000003 len=28873 reads=46 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-28873
>tig00000004 len=14734 reads=7 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-14734
>tig00000005 len=40013 reads=142 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=5972-38394
>tig00000006 len=15015 reads=16 class=contig suggestRepeat=no suggestBubble=yes suggestCircular=no trim=0-15015
>tig00000007 len=16122 reads=10 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=2493-13248
>tig00000008 len=24836 reads=29 class=contig suggestRepeat=no suggestBubble=no suggestCircular=no trim=0-24836
>tig00000009 len=16483 reads=18 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes trim=2500-11818
```
## Discussion
The first contig is probably the complete chromosome of E.faecium because it is the largest and also almost the same size as the genome size of E.faecium.
The other contigs must be plasmids, as mentioned in the original article. Overall, the assembly seems to have turned out to be good as there is nothing unexpected. Proper evaluation with QUAST would give a better picture.