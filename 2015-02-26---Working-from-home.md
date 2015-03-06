Dr. Arvestad replied to our questions. The error message from GMAP apparently won't prevent us from mapping the transcripts. In this sense, I rebuilt the reference database (I had erased the previous). This was done, so that we don't waste time on our next group meeting.

I have saved the logs from the test I did using the -g flag in my home directory, just for safe keeping.

I have tried the mapping of the transcripts with the following command line argument:
`gmapl -d norway_spruce -D /proj/g2015009/diploid_aware/data/ref_db/norway_spruce -f samse /proj/g2015009/diploid_aware/data/cDNA/sitka_cdna_set1.fa > aligned_transcripts.sam`

The error log gave me this entry:
> Allocating memory for ref offset pointers, kmer 15, interval 3...done (134,217,736 bytes, 1.34 sec)
> Allocating memory for ref offsets, kmer 15, interval 3...done (603,694,880 bytes, 5.86 sec)
> Exception:  SIGSEGV--segmentation violation  raised at gmap.c:3503
> Uncaught exception:  SIGSEGV--segmentation violation  raised at gmap.c:3503
> /var/spool/slurmd/job4721759/slurm_script: line 8: 36244 Aborted                 (core dumped) gmapl -d norway_spruce -D /proj/g2015009/diploid_aware/data/ref_db/norway_spruce -f samse /proj/g2015009/diploid_aware/data/cDNA/sitka_cdna_set1.fa > aligned_transcripts.sam

I'm back to where I was on Wednesday. I'm going to search for the "SIGSEGV--segmentation violation  raised at gmap.c:3503" and pursue more attempts at solving this issue.