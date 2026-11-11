## Step 3: Functional Annotation of Structural Variants (Ensembl VEP)

'Ensembl VEP' (Variant Effect Predictor) analyzes structural variants to predict functional consequences on genes, transcripts, and proteins (such as transcript ablation or stop-gained mutations).

### Commands

Command to activate the Conda environment containing 'SURVIVOR' and 'bcftools':
```
conda activate vep
```

Make a new directory:
```
mkdir 04_vep
```

Filter for high-confidence 'PASS' variants from your whole-genome cuteSV output and index them using tabix:
```
bcftools view -f PASS cuteSV_output/CherBrave3_wg.vcf -O z -o 04_vep/CherBrave3_wg.PASS.vcf.gz
tabix -f -p vcf 04_vep/CherBrave3_wg.PASS.vcf.gz
```

Run Ensembl VEP against the reference genome and gene GFF3 annotations:
```
vep \
    --input_file 04_vep/CherBrave3_wg.PASS.vcf.gz \
    --output_file 04_vep/CherBrave3_wg.PASS.VEP.vcf.gz \
    --vcf --compress_output bgzip --force_overwrite \
    --fasta /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta \
    --gff /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.genes.sorted.gff3.gz \
    --distance 1000
```

Filtered PASS VCF Path: 
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_data/02_minimap2/04_vep/CherBrave3_wg.PASS.vcf.gz
```

Annotated VEP VCF Path: 
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_data/02_minimap2/04_vep/CherBrave3_wg.PASS.VEP.vcf.gz
```

Summary HTML Report: 
```
/lustre/isaac24/proj/UTK0505/apenicks/module3_data/02_minimap2/04_vep/CherBrave3_wg.PASS.VEP.vcf.gz_summary.html
```
