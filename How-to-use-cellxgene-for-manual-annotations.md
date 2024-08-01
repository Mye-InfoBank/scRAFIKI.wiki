# Introduction
Welcome to our hands-on introduction to the CELLxGENE tool, a key component of our upcoming STSM. This powerful tool is designed to facilitate your exploration of single-cell datasets, providing an array of features to enhance your research experience. 

To get started, follow the steps outlined here to familiarize yourself with the tool. We also encourage you to dive in and experiment with CELLxGENE independently. Feel free to sample cells and explore its functionalities at your own pace. Enjoy! 

CELLxGENE is a comprehensive toolkit designed for scientists exploring single-cell datasets and atlases. It offers a broad range of features to visualize the data, including giving a view over the different integration methods of diverse datasets, cluster visualization based on metadata annotations, and the ability to visualize individual genes and create/visualize gene sets. The user-friendly interface enhances the efficiency and accessibility of single-cell analysis, allowing for in-depth exploration and collaborative efforts in understanding complex biological information. 

For our *scRAFIKI* (Single-cell RNA-seq Atlas Framework for Integration and Key Insights) project, we have curated two atlases that we invite you to explore using the CELLxGENE tool. You can access and analyze these atlases here: 
- [IBD](https://exbio.wzw.tum.de/ibd_atlas/)
- [Breast cancer](https://exbio.wzw.tum.de/brca_atlas/)
- [Lung cancer](https://exbio.wzw.tum.de/lung_atlas/)
- [Head and neck cancer](https://exbio.wzw.tum.de/hnc_atlas/)

# User interface
![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/4fdda432-05c0-42cd-9829-d212535f442b)

The CELLxGENE interface offers a comprehensive overview of atlas data, with each cell represented as a point in the embedding plot at the center. We have implemented three distinct integration methods (harmony, scvi, scanvi), which you can select using the button located below the embedding plot in the left corner.
CELLxGENE has a toolbar enabling:

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/602ac64c-622f-403f-a61e-c85234d51779)

1. Setting populations to find marker genes
2. Finding marker genes
3. Subset cells based on a current selection
4. Reset to all data
5. Lasso selection tooltip
6. Number coloring and move canvas tooltip
7. Display categorical labels (when coloring by a category)
8. Clip numerical values
9. Undoing actions
10. Redoing actions

On the left side, you'll find all categorical and numerical metadata of the data, starting with the categroical. You can explore all values by expanding the category (>) and color the embedding plot by selecting the "drop" icon on the side.

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/5b71ec3e-17fd-4b44-8c42-eb6cd6ea17b9)

Scrolling down reveals statistical tests and histograms for further analysis of specific qualities.
On the right side, you have options for selecting genes and generating gene sets, which will be explained in more detail in the following steps.

# Instructions for Key Procedures
## Subsetting (Myeloid) cells
- Color the categorical metadata by selecting the "cell_type" of interest (e.g., Myeloid).
- Open all values by clicking on the categorical metadata ">" icon.
- Choose and select only the "Myeloid" cell type.
You will observe that the selected "Myeloid" cells are now visually emphasized in the embedding plot.

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/fe9ac064-92b7-4dc3-8d7d-f0e3fbfea999)

- Click the "Subset cells based on a current selection" button (3) to create the subset.

Now, you can focus on and analyze genes and gene sets specifically within the subset of Myeloid cells, streamlining your exploration.

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/572508d6-9cfd-41da-bd8c-f3a346badee4)

## Exploring marker genes 
- Search for genes of interest, such as known marker genes.
- Expand the gene entry to visualize the distribution via a histogram.
- Color your plot based on the expression of the selected gene.

You can visualize their distribution and observe how they relate to specific cell populations. Additionally, explore bivariate plots to assess potential correlations between the expression of two different genes, by selecting “y” and “x” accordingly. 

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/3d3dfe01-19e6-4918-abe9-73e9f9169f81)

## Exploring gene sets
- Create personalized gene sets by adding a name, description, and a list of genes.
- Analyze the average distribution of values via the histogram
- Select genes for plotting and coloring to investigate co-regulation patterns and expression values.

This functionality empowers you to curate and explore sets of genes, allowing for a more comprehensive analysis of co-regulation patterns and the combined expression dynamics within the datasets.

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/5edbd35f-90de-4b26-a953-8e3cce65fa64)

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/a5d8ab61-8e20-44d8-b9f5-aaa2ab48a7da)

## Enabling marker gene identification 
- Utilize the toolbar to set populations for marker gene identification (as described above) 
- You can also select them by using the “lasso selection toollift” (4)
- Click on the "Set populations to find marker genes" button (1)
- Click on the “Find marker genes" button (2) 

This feature enables the identification of marker genes specific to selected populations and will provide gene sets containing the marker genes and their expression values and analyzed more in detail. 

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/d9f9a02e-becb-42b8-8808-e6e9fe27bd6a)

## Creating new categories
- create a new category with the button in the top left corner and name it 
- add all labels inside the category without assigning any clusters: they should contain 0 cells
- select the cells corresponding to the labels individually
- assign the selected cells

### Categories based on existing Categories (Metadata)

- create the new category
- if you want to change an already existing category assignment, you can duplicate the labels and assignments from existing categories:

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/e534bd4e-9c49-4d76-9356-cbd18f4fa31c)

- create all labels according to the new distributions:

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/37d316f1-db80-4516-8d2c-a602c08e1137)

- color by the category you want to annotate
- select all clusters for one label:

<img src="https://github.com/Mye-InfoBank/SIMBA/assets/120317620/c4a81277-2e76-4957-96fe-92ac2bd3966c" width="800" height="500">

- assign them to the corresponding label:

![image](https://github.com/Mye-InfoBank/SIMBA/assets/120317620/32b58e15-5f69-4c99-8856-f222eb51d6d5)

Here we assigned coarse cell type annotations based on the clustering resolution 2.0 which was generated by the integration method scANVI.


### Categories based on genes and gene sets

- create all labels according to the corresponding genes or gene sets:

<img src="https://github.com/Mye-InfoBank/SIMBA/assets/120317620/aaa6c06d-acad-43f5-b6a9-104f5a4509de" alt="image" width="600" height="auto"><br>

- search for the gene/gene sets and clip the values to assign only cells containing them:

<img src="https://github.com/Mye-InfoBank/SIMBA/assets/120317620/5c10365c-6000-4fac-ad96-1e2e78ddda2e" alt="image" width="400" height="auto">

- assign the cells containing the gene(s) to the corresponding label:

<img src="https://github.com/Mye-InfoBank/SIMBA/assets/120317620/93dce877-1941-44b5-9518-3ef23476ad02" alt="image" width="600" height="auto"><br> 

Here we selected genes of our choice for a better visualisation of the distribution.

# Reference Material
If these functionalities have sparked your interest, we recommend exploring the official CELLxGENE website and engaging with the tutorials. This will provide you with a comprehensive understanding of the tool's capabilities for your single-cell analysis.

- [Website](https://cellxgene.cziscience.com/docs/01__CellxGene)
- [Tutorials](https://cellxgene.cziscience.com/docs/04__Analyze%20Public%20Data/4_1__Hosted%20Tutorials)





