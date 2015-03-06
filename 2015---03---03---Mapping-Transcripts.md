I suggested that instead of trying to map the transcripts to the whole assembly at one go, we could divide the assembly file in multiple smaller assemblies.

This approach paid off, as with smaller reference databases it was possible to use the command line arguments of gmap instead of gmapl. The mapped transcripts were all saved in the sam format. The files were later concatenated and sorted by the mapping quality.

The assembly was initially split into files containing 600,000 contigs with exception of the last file which contained 607,088 contigs. The first part (subset1) was still very big and was further downsized to two more files containing 300,000 contigs each (subset1_1 and subset1_2).

The end of the contigs was obtained by searching for the 600,001st contig and substracting one line from the result:
`/proj/b2010042/assembly/fermi/fermi-diploid-140710/Pabies-diploid.fermi-OVL50.p4.min1000.fasta | head -n 600001 | tail -1`

The files were, then saved with the following commands:
`head -n 91355341 /proj/b2010042/assembly/fermi/fermi-diploid-140710/Pabies-diploid.fermi-OVL50.p4.min1000.fasta | tail -n +50403931 > subset2.fasta`
The head command displays the original file up until the last line that is to be inside the subset, while the tail -n +# displays from the # line.

A total of 11 subsets were constructed and reference databases were built.