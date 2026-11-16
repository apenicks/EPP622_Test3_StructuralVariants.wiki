### Command:

**Activate Conda Environment:** 

```
Conda activate svs
```

**Access directory:** 
```
02_minimaps2_cuteSV
```

**Chromosome 9**

Slurm Script 
```
#!/bin/bash
#SBATCH --job-name cutesv_chr9
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=apenicks@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run cutesv on Chromosome 9 sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cuteSV/*chr9*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  # We need a working directory, separate for each sample, for cutesv
  mkdir -p ${SAMPLE}_workdir

  cuteSV \
  $BAM \
  /lustre/isaac24/proj/UTK0505/module3_data/AppSpring_1.0.0_Hap1.Chr.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8 \
  --chr AppSpring_1.0.0_Hap1_Chr09

done
```

Run the script 
```
sbatch run_chr9.qsh
```

The purpose of the SURVIVOR command in your pipeline is to parse structural variant call files (.vcf) and generate comprehensive summary statistics. It quickly calculates key metrics like total variant counts, variant type breakdowns (such as insertions and deletions), and size distributions, giving you the essential data needed for your practical exam wiki tables.
```
SURVIVOR stats AppSpring2.vcf -1 -1 -1 AppSpring2.vcf.stats.txt
```

**Results**
| Total | DEL | DUP | INS | INV | TRA | 
| --- | --- | --- | --- | --- | --- | 
| 21,468 | 11,561 | 177 | 9,677 | 53 | 0 | 


**Whole-Genome**

**Create a slurm script:**

Whole-Genome
```
#!/bin/bash
#SBATCH --job-name cutesv_wg
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=apenicks@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run cutesv on whole-genome sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cuteSV/*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  # We need a working directory, separate for each sample, for cutesv
  mkdir -p ${SAMPLE}_workdir

  cuteSV \
  $BAM \
  /lustre/isaac24/proj/UTK0505/module3_data/AppSpring_1.0.0_Hap1.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8

done
```

Run the script 
```
sbatch run_wg.qsh
```

The purpose of the SURVIVOR command in your pipeline is to parse structural variant call files (.vcf) and generate comprehensive summary statistics. It quickly calculates key metrics like total variant counts, variant type breakdowns (such as insertions and deletions), and size distributions, giving you the essential data needed for your practical exam wiki tables.
```
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
```
**Results**
| Total | DEL | DUP | INS | INV | TRA | 
| --- | --- | --- | --- | --- | --- | 
| 30,095 | 15,608 | 529 | 13,754204 | 53 | 0 | 


**Chromosome 9 / Targeted Run (AppSpring2 / Chr9) VCF File:**
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cutesv/AppSpring2.vcf
```
**VCF Stats File:**
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cutesv/AppSpring2.vcf.stats.txt
```

**Whole-Genome Run (CherBrave3) VCF File:**
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cutesv/CherBrave3.vcf
```

**VCF Stats File:**
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2_cutesv/CherBrave3.vcf.stats.txt
```


