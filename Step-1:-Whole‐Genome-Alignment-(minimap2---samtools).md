## Step 1: Whole-Genome Alignment (minimap2 + samtools)

### Commands

'minimap2' is a sequence alignment program designed to align genomic DNA or long reads against a reference genome, utilizing the '-x map-hifi' preset sepcifically optimiazed for PacBio HiFi reads. 'samtools' was utilized for coordinate-sort, index, and to generate quality metrics for the resulting alignment files. 

To activate both 'minimap2' and 'samtools' the Conda environment needed to be activated:

```
conda activate svs
```

The directory was made in:
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_test/
```

A slurm job submission script 'minimap2_wg.qsh' to map the pre-trimmed Cornus florida Brave-3 reads 'CherBrave3.trimmed.fq.gz' against the complete reference genome 'AppSpring_1.0.0_Hap1.Chr.fasta', bypassing 'fastplong' re-execution:  

To open a Slurm script:

```
vi minimap2_wg.qsh
```

Text for the script:
```
#!/bin/bash
#SBATCH --job-name minimap2_wg
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=apenicks@utk.edu

eval "$(conda shell.bash hook)"
conda activate svs

WG_REF="/lustre/isaac24/proj/UTK0505/module3_test/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta"
FASTQ="CherBrave3.trimmed.fq.gz"
SAMPLE="CherBrave3_wg"

minimap2 \
  -a -x map-hifi \
  -t 7 \
  $WG_REF \
  $FASTQ \
  | samtools sort -@ 7 -m 6G -O BAM \
  -o $SAMPLE.bam

samtools index $SAMPLE.bam
samtools stats $SAMPLE.bam > $SAMPLE.stats.txt
samtools coverage $SAMPLE.bam > $SAMPLE.coverage.txt
```

To activate the script and submit the alignment job:
```
sbatch minimap2_wg.qsh
```

Input Trimmed Reads Path:
```
/lustre/isaac24/proj/UTK0505/module3_data/01_fastplong/CherBrave3.trimmed.fq.gz
```

Reference Genome Path:
```
/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta
```

Coordinate-Sorted BAM Path:
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_data/02_minimap2_cutesv/CherBrave3_wg.bam
```

Mapping Statistics Path:
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_data/02_minimap2_cutesv/CherBrave3_wg.stats.txt
```





