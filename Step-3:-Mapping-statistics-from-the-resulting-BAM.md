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