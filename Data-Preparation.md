## Data Preparation

GAU-AI accepts SNP genotype data generated from SNP arrays or whole-genome sequencing (vcf).

### Supported Formats

PLINK Binary
```text
dataset.bed
dataset.bim
dataset.fam
```

PLINK Raw Format
```text
dataset.raw
```

Variant Call Format
```text
dataset.vcf
```

### Quality Control

```bash
plink --bfile cattle --geno 0.05 --mind 0.05 --maf 0.01 --make-bed --out cattle_qc
```

### Breed Label File

Example:

```text
IID         Breed
K1087_69    Ongole
K1097_29    Gir
SW003       Sahiwal
```
