The contig selection stage is taking longer than expected, as the results of the alignment seem to map to many different contigs and not only 2. Furthermore, this analysis was initiated in an attempt to have contigs to which one could assess heterozigosity. 

The command to get the transcript accession and the contigs to which it has mapped is the following:
`grep '^@' -v alignment.sorted.sam | awk ' >= 40' | cut -f1,3 | sort | less`
This selects only those transcripts with the highest quality and displays to the output the transcript name followed by the contig accession.

The transcripts that have mapped to exactly two contigs is obtained by:
`grep '^@' -v alignment.sorted.sam | awk ' >= 40' | cut -f1 | sort | uniq -c | sort -nr -k1 | awk ' == 2' | less`
its sum is retrieved by pipping "wc -l" to the output of awk (992 out of 3557 transcripts mapped with a quality score >= 40)

The sorting of contigs by the density of mapped transcripts to a given contig is still going to be performed.

The total amount of contigs that contain transcripts is equal to 8626. (`grep '^@' -v alignment.sorted.sam | awk ' >= 40' | cut -f3 | sort | uniq -c | sort -nr -k1 | wc -l`)

Contigs that contain 2 transcripts totals 296 (`grep '^@' -v alignment.sorted.sam | awk ' >= 40' | cut -f3 | sort | uniq -c | sort -nr -k1 | awk ' == 2' | wc -l`), 3 transcripts are 27 and 4 transcripts or more are 9.

The contig accession on the sam file contains an underscore instead of a colon. Its replacement can be made by
`grep '^@' -v /proj/g2015009/diploid_aware/results/2015-03-03/alignment/alignment.sorted.sam | awk ' >= 40' | cut -f3 | sort | uniq -c | sort -nr -k1 | awk ' >= 4' | awk '{ print }' | tr '_' ':'`
This should give the list of contigs that have at least 4 transcripts mapped to it, without the number and with the underscore replaced by the colon.

The sorting of contigs with no mapped transcripts was done by:
`grep '^@' -v /proj/g2015009/diploid_aware/results/2015-03-03/alignment/alignment.sorted.sam | awk ' == 0' | cut -f3 | sort | uniq | sed -e '1d' | head -n 9 | tr '_' ':'`
9 contigs were chosen to compare the performance of spades with and without known conserved regions.

The script to select reads from the chosen contigs is as follows:
module add bioinfo-tools
module add samtools

``cd /proj/g2015009/diploid_aware/results/2015-03-06/reads``

``samtools index /proj/b2010042/nobackup/fabian_data/diploid/650b/PabiesD.650bPE_filtered.bam``

``for CONTIG_A in `grep '^@' -v /proj/g2015009/diploid_aware/results/2015-03-03/alignment/alignment.sorted.sam | awk ' >= 40' | cut -f3 | sort | uniq -c | sort -nr -k1 |$``

        ``samtools view /proj/b2010042/nobackup/fabian_data/diploid/650b/PabiesD.650bPE_filtered.bam | grep $CONTIG_A > $CONTIG_A.reads650.filtered.fasta``

``done``

``for CONTIG_B in `grep '^@' -v /proj/g2015009/diploid_aware/results/2015-03-03/alignment/alignment.sorted.sam | awk ' == 0' | cut -f3 | sort | uniq | sed -e '1d' | head$``

        ``samtools view /proj/b2010042/nobackup/fabian_data/diploid/650b/PabiesD.650bPE_filtered.bam | grep $CONTIG_B > $CONTIG_B.reads650.filtered.fasta``

``done``

This yielded no results as the accession on the BAM file doesn't contain the letter "c" before the contig number.
A correction was made by introducing the cut command to the pipeline (`cut -c2-`)