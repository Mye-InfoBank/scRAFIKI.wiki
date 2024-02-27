This article will explain in detail how the pipeline is structured and what are the rationales behind it.

# Overview
![](https://raw.githubusercontent.com/Mye-InfoBank/SIMBA/master/www/SIMBA.png)

## Basic description
The pipeline can roughly be structured in 6 sections:
- Preprocessing
- Integration
- Clustering
- Doublet detection
- Metadata generation
- Count treatment
These sections will be described in detail below.


## Some general technical information

In all of theses sections (except count treatment), `pickle` files will be created, containing only new information that is generated in each of the tasks. This prevents high storage usage that would occur if each task would save a full copy of the dataset (which can be tens to hundreds of gigabytes large). These incremental `pickle` files are collected in two nextflow channels: One called `obs` (one-dimensional data: Clustering, QC metrics) and one called `obsm` (multi-dimensional data: UMAP, embeddings). The entries of these channels will then be aggregated onto the `h5ad` file which is generated during the counts section.

# Preprocessing
