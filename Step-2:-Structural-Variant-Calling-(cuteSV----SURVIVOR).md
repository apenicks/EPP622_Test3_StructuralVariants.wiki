## Step 2: Structural Variant Calling (cuteSV + SURVIVOR)

'cuteSV' is a sensitive, high-throughput structural variant caller optimized for long read sequencing, capable of detecting insertions, deletions, inversions, and translocations across a whole genome. 'SURVIVOR stats' is used to generate summary statistics on the resulting VCF file. 

### Commands

Command to activate the Conda environment containing 'cuteSV' and 'SURVIVOR':
```
conda activate svs
```

A new directory is made to store the structural variant output files:
```
mkdir cuteSV_output
```

A Slurm script 'cutesv.wg.qsh' to call structural variants on the whole-genome BAM file and generate VCF statistics:

To create the Slurm script:
```
vi cutesv.wg.qsh
```

The script:
```
#!/bin/bash
#SBATCH --job-name cutesv_wg
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=04:00:00
#SBATCH --mem=32G

eval "$(conda shell.bash hook)"
conda activate svs

WG_REF="/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta"
BAM="CherBrave3_wg.bam"
OUTDIR="cuteSV_output"
PREFIX="CherBrave3_wg"

mkdir -p $OUTDIR

cuteSV \
  $BAM \
  $WG_REF \
  $OUTDIR/$PREFIX.vcf \
  $OUTDIR \
  --threads 8 \
  --max_cluster_bias_INS 100 \
  --diff_read_len_INS 100 \
  --max_cluster_bias_DEL 100 \
  --diff_read_len_DEL 100

SURVIVOR stats $OUTDIR/$PREFIX.vcf -1 -1 -1 $OUTDIR/$PREFIX.vcf.stats.txt
```

Activate the script: 
```
sbatch cutesv_wg.qsh
```

Structural Variant VCF Path:
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_data/02_minimap2/cuteSV_output/CherBrave3_wg.vcf
```

VCF Statstics Path: 
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_data/02_minimap2/cuteSV_output/CherBrave3_wg.vcf.stats.txt
```
