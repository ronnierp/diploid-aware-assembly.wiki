Hanna was unable to attend the last group meeting, so there was many topics which we had to revisit today. The modus operandi was discussed as Hanna thought we should reconsider the way we sorted the data and selected the contigs.

We agreed that after the mapping if we got different levels of expression, then the selection of contigs could be based on transcript expression and the reads wouldn't be filtered. I suggested that if this line of approach were to be followed we should consider extending the contigs based on the transcripts that fall within the selected contigs. Furthermore, I pointed out that if the transcripts are unique, then we should reconsider the approach yet again.

There was a twist in the meeting that we returned to the initial approach. That is the mapped reads would be sorted, in order not to remap the whole genome, but the selection of contigs would be based on transcription expression.

The database built by GMAP showed an error message in the log (Cannot create suffix arrays for large genomes of greater than 2^32 bp). This was assumed to prevent the mapping of the reads. I suggested we tried the -g option of GMAP, in which the cDNA would be mapped to a given DNA fragment (the assembly). I have followed this line of action at the moment, but later I tried it from home. It was not possible, because the software interpreted only the first entry on the assembly file.

Before giving up on GMAP, we tried mapping the transcript to the built data base. I have reached an error concerning memory, to which I found comments on a bioinformatic community forum. They advised to alternate the -B option of the assembler. I have tried setting to -B 4, but had no success. This made me consider the use of TopHat.

It took me some time to read on how to build an index from TopHat. (It actually has to come from bowtie) I wrote the script for building the index, but it took more than the 2h threshold I have set. Given this scenario I suggested that we asked for help from Dr. Arvestad.

I also built a script to look at the reads. I did that for the raw reads. When I got back to the lab, Hanna and Mark told me the file didn't contain any sequences. Then, I wrote another script for the filtered reads. Later that day, at home I looked at the files and they in fact contain the reads, one has to skip the headers to read the entries.

We haven't assigned individual responsabilities, but there are some milestones we should reach. Week 1: map the transcripts, select contigs and reads; Week 2: extend contigs with SPADES and compare with the base case; Week 3: assess heterozigosity and characterize flanking sequences.