<img width="80%" height="80%" alt="LOGO_1@2000x" src="https://github.com/user-attachments/assets/e81fbc4f-66e1-4337-8871-d0a03605f96b" />

# HRGV: Human Reference Gut Virome
#### HRGV provides 857,289 high-confidence human gut viral genomes representing 251,038 species-level vOTUs.
#### HRGV protein database comprises 14 million non-redundant protein sequences, of which 66.3% are functionally annotated.
#### 90.6% of viral genomes in HRGV are linked to at least one host genome.




### License

This project is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/deed.en).

[![CC BY 4.0][cc-by-shield]][cc-by]

[cc-by]: http://creativecommons.org/licenses/by/4.0/
[cc-by-shield]: https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg

## Overview of MRGV
#### Phylogenetic tree of 210,466 duplodnaviria vOTUs of HRGV
<img width="70%" height="70%" alt="HRGV_git_tree" src="https://github.com/user-attachments/assets/1ed84d1d-097a-4f84-b952-0093c3587da4" />

## HRGV construction pipeline
<img width="6889" height="6515" alt="pipelin2" src="https://github.com/user-attachments/assets/d022bb04-58ac-4e36-8abd-b68864f20ca4" />


## HRGV Data

The Human Reference Gut Virome (HRGV) comprises **857,289 viral genomes** grouped into **251,038 species-level viral operational taxonomic units (vOTUs)**. Genome sequences, metadata, protein resources, host-association data and Kraken2 databases are available on Zenodo.

**Repository:** [HRGV on Zenodo](https://zenodo.org/records/24434073)  
**DOI:** [10.5281/zenodo.24434073](https://doi.org/10.5281/zenodo.24434073)

### 01. Genome metadata

| File | Description | Download |
| --- | --- | --- |
| `HRGV_vOTU_REPR_GENOMES_META.tsv` | Metadata for representative genomes of 251,038 species-level vOTUs | [Download (69.1 MB)](https://zenodo.org/records/24434073/files/HRGV_vOTU_REPR_GENOMES_META.tsv?download=1) |
| `HRGV_ALL_GENOMES_META.tsv` | Metadata for all 857,289 viral genomes | [Download (438.0 MB)](https://zenodo.org/records/24434073/files/HRGV_ALL_GENOMES_META.tsv?download=1) |

### 02. Viral genomes

| File | Description | Download |
| --- | --- | --- |
| `HRGV_ALL_GENOMES.tar.gz` | All 857,289 viral genomes in HRGV | [Download (11.27 GB)](https://zenodo.org/records/24434073/files/HRGV_ALL_GENOMES.tar.gz?download=1) |

### 03. Proteins and protein clusters

| File | Description | Download |
| --- | --- | --- |
| `HRGV_54235010_ALL_PROTEINS.tar.gz` | All 54,235,010 predicted protein sequences | [Download (9.46 GB)](https://zenodo.org/records/24434073/files/HRGV_54235010_ALL_PROTEINS.tar.gz?download=1) |
| `HRGV_PC100.tar.gz` | 14,011,230 protein clusters at 100% amino acid sequence identity | [Download (7.40 GB)](https://zenodo.org/records/24434073/files/HRGV_PC100.tar.gz?download=1) |
| `HRGV_PC90.tar.gz` | 4,952,400 protein clusters at 90% amino acid sequence identity | [Download (3.30 GB)](https://zenodo.org/records/24434073/files/HRGV_PC90.tar.gz?download=1) |
| `HRGV_PC70.tar.gz` | 2,959,662 protein clusters at 70% amino acid sequence identity | [Download (2.44 GB)](https://zenodo.org/records/24434073/files/HRGV_PC70.tar.gz?download=1) |
| `HRGV_PC50.tar.gz` | 2,285,945 protein clusters at 50% amino acid sequence identity | [Download (2.17 GB)](https://zenodo.org/records/24434073/files/HRGV_PC50.tar.gz?download=1) |
| `HRGV_PC30.tar.gz` | 2,059,903 protein clusters at 30% amino acid sequence identity | [Download (2.08 GB)](https://zenodo.org/records/24434073/files/HRGV_PC30.tar.gz?download=1) |
*Each file contains amino acid sequences of representatives and corresponding functional annotation metadata*

### 04. Virus–host associations

| File | Description | Download |
| --- | --- | --- |
| `HRGV_251038_MQHC_vOTU_LEVEL_HOST_META.tsv` | Host-association metadata at the vOTU level | [Download (35.9 MB)](https://zenodo.org/records/24434073/files/HRGV_251038_MQHC_vOTU_LEVEL_HOST_META.tsv?download=1) |
| `HRGV_CRISPR_INTEGRATION_non_redundant_profile.tsv.gz` | Non-redundant virus–host association profiles combining CRISPR and integration evidence | [Download (595.3 MB)](https://zenodo.org/records/24434073/files/HRGV_CRISPR_INTEGRATION_non_redundant_profile.tsv.gz?download=1) |
| `HRGV_857289_HRGMv2_NR_155221_CRISPR_BLASTN_FLTR.tsv.gz` | Filtered CRISPR spacer BLASTN matches supporting virus–host associations | [Download (1.31 GB)](https://zenodo.org/records/24434073/files/HRGV_857289_HRGMv2_NR_155221_CRISPR_BLASTN_FLTR.tsv.gz?download=1) |
| `HRGV_HOST_INTEGRATION_META.csv` | Viral genome integration metadata | [Download (602.4 MB)](https://zenodo.org/records/24434073/files/HRGV_HOST_INTEGRATION_META.csv?download=1) |
| `HRGV_HOST_BREATH_METADATA.csv` | Inferred viral host-range metadata | [Download (219.4 MB)](https://zenodo.org/records/24434073/files/HRGV_HOST_BREATH_METADATA.csv?download=1) |

### 05. tRNA annotations

| File | Description | Download |
| --- | --- | --- |
| `HRGV_tRNA_META.tsv` | Predicted tRNA annotations for HRGV genomes | [Download (122.8 MB)](https://zenodo.org/records/24434073/files/HRGV_tRNA_META.tsv?download=1) |

### 06. Kraken2 databases

| File | Description | Download |
| --- | --- | --- |
| `HRGV_vOTU_REPR_KRAKEN2_DB.tar.gz` | Kraken2 database based on vOTU representative genomes | [Download (9.50 GB)](https://zenodo.org/records/24434073/files/HRGV_vOTU_REPR_KRAKEN2_DB.tar.gz?download=1) |
| `HRGV_CONCAT_VARIANT_KRAKEN2_DB.tar.gz` | Kraken2 database: concatenated-variant version | [Download (18.64 GB)](https://zenodo.org/records/24434073/files/HRGV_CONCAT_VARIANT_KRAKEN2_DB.tar.gz?download=1) |
| `HRGV_CONCAT_vOTUs_KRAKEN2_DB.tar.gz` | Kraken2 database: concatenated-vOTU version | [Download (16.92 GB)](https://zenodo.org/records/24434073/files/HRGV_CONCAT_vOTUs_KRAKEN2_DB.tar.gz?download=1) |


>  * Uniqueness.py : Calculate Uniqueness based on distance matrix, with/without cage mates
>  * Maaslin2.R : Running Masslin2 to extract significantly differential viral taxa
>  * XGBoostRegressor.py : Running XGBoostRegressor to predict mice ages using viral genus abundance table

