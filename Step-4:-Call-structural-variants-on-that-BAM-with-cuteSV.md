Samtools stats on the whole-genome alignment file (CherBrave3_wg.bam) and (CherBrave3_chr9.bam) to compute mapping metrics such as total read counts, error rates, and alignment quality. The redirection operator (>) then saves this output into a dedicated text file (CherBrave3_wg.bam.stats.txt and CherBrave3_chr9.bam.stats.txt) providing the mapping statistics required for documentation in your computational genomics practical exam wiki.

Whole-Genome Command: samtools stats CherBrave3_wg.bam > CherBrave3_wg.bam.stats.txt

Whole-Genome BAM Stats File:

/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2/CherBrave3_wg.bam.stats.txt

Chromosome 9 BAM Stats File:

/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2/CherBrave3_chr9.bam.stats.txt