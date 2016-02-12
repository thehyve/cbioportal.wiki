The metaImport script can be used to automate the process of validating and loading datasets. It has some nice features like an extra option to only load datasets that completely pass validation (i.e. with no errors, while warnings can be explicitly allowed by the user). 

```
TODO - describe commands to run this script
```

## Development / debugging mode

For developers and specific testing purposes, an extra script is also available which can be called directly, regardless of validation results. 

To run the importer type the following commands when in the folder `<your_cbioportal_dir>/core/src/main/scripts/importer`: 

```
 export PORTAL_HOME=<your_cbioportal_dir>
```

and then 

```
./cbioportalImporter.py -s <path to study directory>
```

#### Example:

```
./cbioportalImporter.py -s ../../../test/scripts/test_data/study_es_0/
```

**NB:** because this test study `study_es_0` is also called `brca_tcga_pub`, it will remove `brca_tcga_pub` study from DB before loading it. 

