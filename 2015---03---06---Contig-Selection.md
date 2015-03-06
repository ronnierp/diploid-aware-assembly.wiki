The contig selection stage is taking longer than expected, as the results of the alignment seem to map to many different contigs and not only 2. Furthermore, this analysis was initiated in an attempt to have contigs to which one could assess heterozigosity. 

The command to get the transcript accession and the contigs to which it has mapped is the following:
grep '^@' -v alignment.sorted.sam | awk '$5 >= 40' | cut -f1,3 | sort | less
This selects only those transcripts with the highest quality and displays to the output the transcript name followed by the contig accession.

The transcripts that have mapped to exactly two contigs is obtained by:
grep '^@' -v alignment.sorted.sam | awk '$5 >= 40' | cut -f1 | sort | uniq -c | sort -nr -k1 | awk '$1 == 2' | less
its sum is retrieved by pipping "wc -l" to the output of awk (992 out of 3557 transcripts mapped with a quality score >= 40)

The sorting of contigs by the density of mapped transcripts to a given contig is still going to be performed.