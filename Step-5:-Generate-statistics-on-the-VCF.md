
**Explanation:** The command filters the VCF statistical file information to extract summary metrics marked with the "SN" prefix. It then removes the redundant prefix column to output a readable list of key variant statistics. 

**Command:** 
```
grep "^SN" cuteSV_output_chr9/CherBrave3_chr9.vcf.stats.txt | cut -f 2-
```

**Command:** 
```
grep "^SN" cuteSV_output_wg/CherBrave3_wg.vcf.stats.txt | cut -f 2-
```

| Sample | Chromosome 9 Run (CherBrave3_chr9) | Whole-Genome Run (CherBrave3_wg)| 
| --- | --- | --- | 
| Reference Genome | AppSring_Hap1_Chr9.fasta | AppSpring_1.0.0_Hap1.Chr.fasta | 
| Total SV Records | 30,095 | 77,886 | 
| Total Indels (INS/DEL) | 29,362 | 74,550 | 
| SNPs/MNPs | 0 | 0 | 
| Complex Variants | 733 | 508 | 
| Coverage | 99.44% (181.98x depth)| 97.62% (25.61x depth) | 


**Coverage Evaluation of Chromosome 9 (Lab Run) versus the Whole-Genome (Specific to Chromosome 9)**

| Mapping Metrics | Chromosome 9 (Targeted Lab Run) | Chromosome 9 (Whole-Genome Run)| 
| --- | --- | --- | 
| Chromsome Length | 96,476,405bp | 96,476,405bp | 
| Total Mapped Reads | 6,278,450 | 221,022 | 
| Covred Bases| 95,934,163bp| 94,180,792bp | 
| Breadth of Coverage | 99.44% | 97.62% | 
| Mean Depth | 181.98x | 25.61x | 
| Mean Mapping | 36.4| 52.7 | 


**Coverage Details of the Chromosome 9**
**Command:** 
```
cat CherBrave3_chr9.coverage.txt
```
**File Location of 'Cherbrave3.coveragetxt':** 
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2
```

| Chromosome | startpos | endpos | numreads | covbases | coverage | meandepth | meanbaseq | meanmapq |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| AppSpring_1.0.0_Hap1_Chr09 | 1 | 96476405 | 6278450 | 95934163 | 99.438 | 181.979 | 81 | 36.4 | 


**Coverage Details of the Whole-Genome**
**Command:** 
```
cat CherBrave3_wg.coverage.txt
```
**File Location of 'Cherbrave3_wg.coveragetxt':** 
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2
```

| Chromosome | startpos | endpos | numreads | covbases | coverage | meandepth | meanbaseq | meanmapq |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| AppSpring_1.0.0_Hap1_Chr01 | 1 | 123,763,987 | 283,693 | 115,420,378 | 93.2585 | 24.9907 | 80.8 | 52.3 | 
| AppSpring_1.0.0_Hap1_Chr02 | 1 | 114,982,199 | 260,235 | 110,610,969 | 96.1983 | 25.4969 | 80.8 | 52.3 | 
| AppSpring_1.0.0_Hap1_Chr03 | 1 | 9,9349,575 | 224,658 | 96,316,926 | 96.9475 | 25.3859 | 80.8 | 51.4 | 
| AppSpring_1.0.0_Hap1_Chr04 | 1 | 106,839,336 | 248,741 | 102,173,835 | 95.6332 | 25.2717 | 80.8 | 52 | 
| AppSpring_1.0.0_Hap1_Chr05 | 1 | 118,921,384 | 278,703 | 117,589,625 | 98.8801 | 26.5239 | 80.8 | 52.7 | 
| AppSpring_1.0.0_Hap1_Chr06 | 1 | 110,187,965 | 251,252 | 106,749,502 | 96.8795 | 25.398 | 80.8 | 51.8 | 
| AppSpring_1.0.0_Hap1_Chr07 | 1 | 91,384,834 | 230,855 | 85,143,828 | 93.1706 | 24.7469 | 80.7 | 52.6 | 
| AppSpring_1.0.0_Hap1_Chr08 | 1 | 100,977,634 | 231,222 | 97,139,688 | 96.1992 | 25.5635 | 80.9 | 52.7 | 
| AppSpring_1.0.0_Hap1_Chr09 | 1 | 96,476,405 | 221,022 | 94,180,792 | 97.6205 | 25.609 | 80.8 | 52.7 | 
| AppSpring_1.0.0_Hap1_Chr10 | 1 | 117,696,505 | 274958 | 115818088 | 98.404 | 26.6288 | 80.8 | 52 | 
| AppSpring_1.0.0_Hap1_Chr11 | 1 | 140,745,758 | 399431 | 137250725 | 97.5168 | 28.368 | 80.8 | 53.8 | 

**Chromosome 9 Structural Variant Breakdown (by Type)** 
Sample Name | Deletions (DEL) | Duplications (DUP) | Inversions (INV) | Insertions (INS) | Translocations (TRA) | Total SVs
-- | -- | -- | -- | -- | -- | -- |
CherBrave3 (CherBrave3.vcf.stats.txt_CHR) | 15,608 | 529 | 204 | 13,754 | 0 | 30,095 |
AppSpring2 (AppSpring2.vcf.stats.txt_CHR) | 11,561 | 177 | 53 | 9,677 | 0 | 21,468 |

File Path: 

/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cutesv/CherBrave3.vcf.stats.txt

/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cutesv/CherBrave3.vcf.stats.txt_CHR



**Size Distribution Breakdown (from CherBrave3.vcf.stats.txt)**
Size Range (Len) | Deletions (Del) | Duplications (Dup) | Inversions (Inv) | Insertions (Ins) | Translocations (Tra)
-- | -- | -- | -- | -- | --
0–50bp | 3,892 | 0 | 3 | 3,836 | 0
50–100bp | 3,110 | 0 | 4 | 3,030 | 0
100–1000bp | 5,529 | 104 | 57 | 4,115 | 0
1000–10000bp | 2,411 | 338 | 73 | 2,712 | 0
10000+bp | 666 | 87 | 67 | 61 | 0


File Path: 

/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cutesv/AppSpring2.vcf.stats.txt

/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cutesv/AppSpring2.vcf.stats.txt_CHR