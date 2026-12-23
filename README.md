<p align="center">
  <img width="500" height="331" alt="500px-Verde_island_Batangas2" src="https://github.com/user-attachments/assets/42840d84-ea72-49c1-8574-fd1bf7216f15" />
</p>

# _"Winners and losers among coral reef fishes in Isla Verde, Philippines, after more than a century of environmental and anthropogenic change"_

Analysis of low-coverage whole genome sequencing data for three coral reef species, _Parupeneus barberinus_ (Pa. barberinus/Pbb), _Pseudanthias cheirospilos_ (Ps. cheirospilos/Psq), and _Pomacentrus brachialis_ (Po. brachialis/Pba) collected from Isla Verde, Philippines. This repository accompanies the manuscript submitted to The Philippine Journal of Fisheries.

One of the species in this study was previously _Ps. squamipinnis_ but following Kuiter (2004) and Heemstra and Heemstra (2022), records of _Ps. squamipinnis_ oustide of the western Indian Ocean have been assigned to _Ps. cheirospilos_, previously a synonym of _Ps. squamipinnis_.


# Content

This page summarizes the approach taken for processing low-coverage whole-genome squences for USS _Albatross_ and Contemporary samples. This repository can be found in the ODU HPC Repository:

```
/archive/carpenterlab/pire/pire_islaverde
```


# Open source data

Information on the GEOME repository for the three coral reef species included in this study is as follows:

| Species | GEOME Expedition Name	| GEOME Expedition GUID	| NCBI Project Title| NCBI Bioproject Accession Number |
|---|---|---|---|---|---|---|
| _Pa. barberinus_ Albatross | Pbb_1908_Puerto-Galera_Oriental-Mindoro_lcwgs | https://n2t.net/ark:/21547/Fpk2 | Parupeneus_barberinus_1908_Puerto-Galera_Oriental-Mindoro_lcwgs | PRJNA1171860 |
| _Pa. barberinus_ Contemporary | Pbb_2022_Batangas-City_Batangas_lcwgs | https://n2t.net/ark:/21547/FqK2 | Parupeneus_barberinus_2022_Batangas-City_Batangas_lcwgs | PRJNA1170328 |
| _Ps. squamipinnis_ Albatross |
| _Ps. squamipinnis_ Contemporary |
| _Po. brachialis_ Albatross |
| _Po. brachialis_ Contemporary |

---

# Bioinformatics Pipeline
<p align="center">
  <img width="600" height="338" alt="IslaVerdeBioinformatics" src="https://github.com/user-attachments/assets/c253f66a-ba02-48f4-9a14-0fcbf62a034c" />
</p>
The general process followed for analyzing the 3 species are summarized above.

_De novo_ genome assembly only proceeded for _Ps. cheirospilos_ since assembled genomes were available for _Pa. barberinus_ and _Po. brachialis_ from Iridian.

Steps 1 and 2 are summarized below. For steps 3 to 5, custom nextflow pipelines were written for the Old Dominion University (ODU) High Performance Computing Cluster (HPC). GitHub documentation for each species are found below:
|Species| Nextflow Pipeline Github Page|
| _Pa. barberinus_ | [pire_parupeneus_barberinus_lcwgs_nf](https://github.com/philippinespire/pire_parupeneus_barberinus_lcwgs/tree/main/xxx)|
| _Ps. cheirospilos_ | [pire_pseudanthias_squamipinnis_lcwgs_nf](https://github.com/philippinespire/pire_pseudanthias_squamipinnis_lcwgs/tree/main/2nd_sequencing_run)|
| _Po. brachialis_ | [pire_pomacentrus_brachialis_lcwgs_nf](https://github.com/philippinespire/pire_pomacentrus_brachialis_lcwgs/tree/main/2nd_sequencing_run)|

## 1. Pre-Processing

Pre-processing sequences for Albatross and Contemporary individuals were done following the [fq_gz_processing pipeline](link here)

Each species were processed separately. Details and links are summarized below:

|Species | Processed by | Date | Link to steps followed |
| _Pa. barberinus_ | Gianna Mazzei | August 2024 | [2nd sequencing run](https://github.com/philippinespire/pire_parupeneus_barberinus_lcwgs/tree/main/2nd_sequencing_run)|
| _Ps. squamipinnis_ | Jem Baldisimo-Sepulveda | xxx | [xx sequencing run](https://github.com/philippinespire/pire_pseudanthias_squamipinnis_lcwgs/tree/main/2nd_sequencing_run)|
| _Po. brachialis_ | Jem Baldisimo-Sepulveda | xxx | [xx sequencing run](https://github.com/philippinespire/pire_pomacentrus_brachialis_lcwgs/tree/main/2nd_sequencing_run)|

## 2. _De novo_ Genome Assembly

_De novo_ genome assembly only proceeded for _Ps. squamipinnis_. Steps followed can be accessed [here](link).
Assembled genomes were available for _Pa. barberinus_ and _Po. brachialis_ from Iridian.

## 3. Paralog Detection
This step takes modern reads and identifies paralogous regions and was based on the [nf-paralog pipeline](link).

## 4. Mapping 

In this step, sequences are pushed through the [nf-trim-generode pipeline] (link) to trim, map, re-scale and re-align Albatross and Contemporary sequences.

First, Contemporary sequences were trimmed based on the average length of Albatross sequences. Then both datasets were mapped with the same mapper (bwamem). Repeats were masked in the reference genome, which can be merge with the paralog mask output by nf-paralog (step 3 previously). The reference genome for _Pa. barberinus_ and _Po. brachialis_ were from Iridian, while the reference genome for _Ps. squamipinnis_ were assembled _de novo_. QA/QC was run using with fastp, fastqc, amber, and mapdamage.

## 5. Genotyping and Population Genomics Analyses

This step ran ANGSD for genotypes then calculated diversity on snps and ran a PCA using the [nf-angsd-diversity pipeline](link). LD pruning, admixture, and FST are ran.

After the "all SNPs" dataset was ran, the same analyses were done for the neutral SNP dataset. Neutral SNPs were identified using the [nf-angsd-selection pipeline](link), which is the same as the nf-angsd-diversity pipeline, but applied to the putatively neutral SNPs, including monomorphic sites.

---

# Figures & Plots

Figures and plots were created using the following R.scripts:

