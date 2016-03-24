The cBioPortal scripts package provides a simple script to update your local `gene` and `gene_alias` tables based on a new version of the [NCBI genes file](ftp://ftp.ncbi.nih.gov/gene/DATA/GENE_INFO/Mammalia/Homo_sapiens.gene_info.gz).

## Cleaning up DB (in case of new installation)

Execute these steps in case you want to reset your DB to the most recent genes list from NCBI.

Steps:
1- Remove all studies from your installation. You can use the [study removal tool](Development%2C-debugging-and-maintenance-mode-using-cbioportalImporter#deleting-a-study)
## Updating gene table

TODO

## Running the script

To run the script type the following commands when in the folder `<your_cbioportal_dir>/core/src/main/scripts`: 

```
 export PORTAL_HOME=<your_cbioportal_dir>
```

and then 

```
./importGenes.pl <ncbi_genes.txt>
```

#### Example:

```console
./importGenes.pl  Homo_sapiens_gene_info.txt
```

