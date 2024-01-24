This page should contain a comprehensive guide on how to preprocess datasets for usage with SIMBBA:

# Loading the Anndata object

For all of the samples of the dataset you will need:
- matrix.mtx : containing the gene expression matrix
- features/genes.tsv : containing the gene names and counts
- barcodes file : containing the barcodes of the cells

We have implemented the function load_mtx to create the anndata object:
you need to 

```
def load_mtx(mtx_path: str, barcodes_path: str, features_path: str, sample_name: str | None = None) -> ad.AnnData:
    adata = sc.read_mtx(mtx_path).transpose()
    
    barcodes = pd.read_csv(barcodes_path, header=None, sep='\t', names=['barcodes'])
    features = pd.read_csv(features_path, header=None, sep='\t', names=['gene_ids', 'gene_names'])

    adata.obs_names = sample_name + "_" + barcodes['barcodes'] if sample_name is not None else barcodes['barcodes']
    adata.var_names = features['gene_ids']
    adata.var['gene_names'] = features['gene_names'].values
    
    if sample_name is not None:
        adata.obs['sample'] = sample_name

    return adata

```
you might also need to concat the single samples to create the whole anndata object:




