Before starting this section, please make sure that your data is preprocessed as described in the [Dataset preparation](https://github.com/Mye-InfoBank/SIMBA/wiki/Dataset-preparation) section of this wiki. 

# Pipeline execution
The pipeline can be used with the following command:
```
nextflow run Mye-InfoBank/SIMBA -resume -profile <YOUR_PROFILE> --samplesheet "samplesheet.csv"
```
## Samplesheet
The samplesheet is a csv file with the following column names as header:
| Column | Description | Default |
| --- | --- | --- |
| id | The dataset identifier, needs to be unique across datasets | *required* |
| input_adata | Path to the input AnnData object | *required* |
| min_counts | Minimum number of counts per cell | 0 |
| max_counts | Maximum number of counts per cell | Infinity |
| min_genes | Minimum number of genes per cell | 0 |
| max_genes | Maximum number of genes per cell | Infinity |
| max_pct_mito | Maximum percentage of mitochondrial genes per cell | 100 |
| run_solo | Run SOLO for doublet detection | true |

Cell filtering will be handled by the pipeline if the respective columns are specified. If filtering has been done before, the columns can be omitted.

## Profiles
The following profiles are available:
- `standard`: Run the pipeline on your local machine without containerization, requires all dependencies to be installed (not recommended)
- `docker` (if running on an ARM-based machine, use `docker,arm`)
- `singularity`
- `podman`
- `shifter`
- `charliecloud`
- `apptainer`
- `gitpod`