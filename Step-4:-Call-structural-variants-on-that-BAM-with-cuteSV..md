### Command:

**Activate Conda Environment:** 

```
Conda activate svs
```

**Make a new directory:** 
```
mkdir 03_cutesv
```

**Chromosome 9**

Slurm Script 
```
#!/bin/bash
#SBATCH --job-name=cutesv_chr9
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

# Define working directory and data paths
WORKDIR="/lustre/isaac24/proj/UTK0505/apenicks/module3_test/02_minimap2"
DATA_DIR="/lustre/isaac24/proj/UTK0505/module3_data"
cd $WORKDIR

echo "=== Starting Chromosome 9 Pipeline at $(date) ==="

# 1. Generate BAM stats and coverage reports
samtools stats CherBrave3_chr9.bam > CherBrave3_chr9.bam.stats.txt
samtools coverage CherBrave3_chr9.bam > CherBrave3_chr9.coverage.txt

# 2. Run cuteSV using the Chromosome 9 reference FASTA
mkdir -p cuteSV_output_chr9
cuteSV \
  CherBrave3_chr9.bam \
  $DATA_DIR/reference/AppSpring_Hap1_Chr9.fasta \
  CherBrave3_chr9.vcf \
  cuteSV_output_chr9/ \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8

# 3. Generate VCF stats using SURVIVOR
SURVIVOR stats CherBrave3_chr9.vcf -1 -1 -1 cuteSV_output_chr9/CherBrave3_chr9.vcf.stats.txt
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
DATA_DIR="/lustre/isaac24/proj/UTK0505/module3_data"
cd $WORKDIR

echo "=== Starting Whole-Genome Pipeline at $(date) ==="

# 1. Generate BAM stats and coverage
samtools stats CherBrave3_wg.bam > CherBrave3_wg.bam.stats.txt
samtools coverage CherBrave3_wg.bam > CherBrave3_wg.coverage.txt

# 2. Run cuteSV
mkdir -p cuteSV_output_wg
cuteSV \
  CherBrave3_wg.bam \
  $DATA_DIR/reference/AppSpring_1.0.0_Hap1.Chr.fasta \
  CherBrave3_wg.vcf \
  cuteSV_output_wg/ \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8

# 3. Generate VCF stats
bcftools stats CherBrave3_wg.vcf > cuteSV_output_wg/CherBrave3_wg.vcf.stats.txt

echo "=== Whole-Genome Pipeline Completed at $(date) ==="
```

Run the script 
```
sbatch run_chr9.qsh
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
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/03_cutesv/AppSpring2.vcf
```
**VCF Stats File:**
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/03_cutesv/AppSpring2.vcf.stats.txt
```

**Whole-Genome Run (CherBrave3) VCF File:**
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/03_cutesv/CherBrave3.vcf
```

**VCF Stats File:**
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/03_cutesv/CherBrave3.vcf.stats.txt
```


