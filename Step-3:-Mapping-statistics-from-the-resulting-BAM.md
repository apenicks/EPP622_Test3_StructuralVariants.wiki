Samtools stats on the whole-genome alignment file (CherBrave3_wg.bam) and (CherBrave3_chr9.bam) to compute mapping metrics such as total read counts, error rates, and alignment quality. The redirection operator (>) then saves this output into a dedicated text file (CherBrave3_wg.bam.stats.txt and CherBrave3_chr9.bam.stats.txt) providing the mapping statistics required for documentation in your computational genomics practical exam wiki.
### Commands

**Command to activate the Conda environment for samtools:**
```
conda activate svs
```

**Command to activate samtools stats for Chromosome 9:**
```
samtools stats CherBrave3_chr9.bam > CherBrave3_chr9.bam.stats.txt
```

**Command to activate samtools stats for the Whole-Genome:**
```
samtools stats CherBrave3_wg.bam > CherBrave3_wg.bam.stats.txt
```

**Whole-Genome BAM Stats File:**
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cutesv/CherBrave3_wg.bam.stats.txt
```

**Chromosome 9 BAM Stats File:**
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cutesv/CherBrave3_chr9.bam.stats.txt
```

**Results from the 'CherBrave3_wg.bam.stats.txt' file:**
```
# This file was produced by samtools stats (1.24+htslib-1.24) and can be plotted using plot-bamstats
# This file contains statistics for all reads.
# The command line was:  stats CherBrave3_wg.bam
# CHK, Checksum [2]Read Names   [3]Sequences    [4]Qualities
# CHK, CRC32 of reads which passed filtering followed by addition (32bit overflow)
CHK     f3492b7d        c6493b78        22f4826a
# Summary Numbers. Use `grep ^SN | cut -f 2-` to extract this part.
SN	raw total sequences:    2172689 # excluding supplementary and secondary reads
SN	filtered sequences:     0
SN	sequences:	2172689
SN	is sorted:	1	# sorted by coordinate
SN	1st fragments:  2172689
SN	last fragments: 0
SN	reads mapped:   2170659
SN	reads mapped and paired:        0	# paired-end technology bit set + both mates mapped
SN	reads unmapped: 2030
SN	reads properly paired:  0	# proper-pair bit set
SN	reads paired:   0	# paired-end technology bit set
SN	reads duplicated:	0	# PCR or optical duplicate bit set
SN	reads MQ0:	2101    # mapped and MQ=0
SN	reads QC failed:        0
SN	non-primary alignments: 1255712
SN	supplementary alignments:	734111
SN	total length:   32298442753     # ignores clipping
SN	total first fragment length:    32298442753     # ignores clipping
SN	total last fragment length:     0	# ignores clipping
SN	bases mapped:   32277981506     # ignores clipping
SN	bases mapped (cigar):   32050847037     # more accurate
SN	bases trimmed:  0
SN	bases duplicated:	0
SN	mismatches:     1577390090	# from NM fields
SN	error rate:     4.921524e-02    # mismatches / bases mapped (cigar)
SN      average length: 14866
SN      average first fragment length:  14866
SN	average last fragment length:   0
SN	maximum length: 52767
SN	maximum first fragment length:  52767
SN	maximum last fragment length:   0
SN	average quality:        80.7
SN	insert size average:    0.0
SN	insert size standard deviation: 0.0
SN	inward oriented pairs:  0
SN	outward oriented pairs: 0
SN	pairs with other orientation:   0
SN	pairs on different chromosomes: 0
SN	percentage of properly paired reads (%):        0.0
```

**Results from the 'CherBrave3_chr9.bam.stats.txt' file:**
```
# This file was produced by samtools stats (1.24+htslib-1.24) and can be plotted using plot-bamstats
# This file contains statistics for all reads.
# The command line was:  stats CherBrave3_chr9.bam
# CHK, Checksum [2]Read Names   [3]Sequences    [4]Qualities
# CHK, CRC32 of reads which passed filtering followed by addition (32bit overflow)
CHK     445d955f        22c78a26        06bfccba
# Summary Numbers. Use `grep ^SN | cut -f 2-` to extract this part.
SN	raw total sequences:    1947086 # excluding supplementary and secondary reads
SN	filtered sequences:     0
SN	sequences:	1947086
SN	is sorted:	1	# sorted by coordinate
SN	1st fragments:  1947086
SN	last fragments: 0
SN	reads mapped:   1947086
SN	reads mapped and paired:        0	# paired-end technology bit set + both mates mapped
SN	reads unmapped: 0
SN	reads properly paired:  0	# proper-pair bit set
SN	reads paired:   0	# paired-end technology bit set
SN	reads duplicated:	0	# PCR or optical duplicate bit set
SN	reads MQ0:	10973   # mapped and MQ=0
SN	reads QC failed:        0
SN	non-primary alignments: 6204293
SN	supplementary alignments:	4331364
SN	total length:   29656007719     # ignores clipping
SN	total first fragment length:    29656007719     # ignores clipping
SN	total last fragment length:     0	# ignores clipping
SN	bases mapped:   29656007719     # ignores clipping
SN	bases mapped (cigar):   17978443922     # more accurate
SN	bases trimmed:  0
SN	bases duplicated:	0
SN	mismatches:     2221073767	# from NM fields
SN      error rate:     1.235409e-01    # mismatches / bases mapped (cigar)
SN      average length: 15231
SN      average first fragment length:  15231
SN	average last fragment length:   0
SN	maximum length: 52767
SN	maximum first fragment length:  52767
SN	maximum last fragment length:   0
SN	average quality:        80.6
SN	insert size average:    0.0
SN	insert size standard deviation: 0.0
SN	inward oriented pairs:  0
SN	outward oriented pairs: 0
SN	pairs with other orientation:   0
SN	pairs on different chromosomes: 0
SN	percentage of properly paired reads (%):        0.0
```
