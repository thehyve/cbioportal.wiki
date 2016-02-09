# Data Loading
## General Overview
Getting your study data into cBioPortal involves two steps:

1. Validating your study data
2. Loading your study data

Before these steps can be performed, your data files need to comply to the format required for the data type and each file must have a meta file. This page describes what your meta and data files should look like, how you can load your data and how you can remove a study from cBioPortal. 
Information on data validation can be found on a separate page, here.

## Meta and Data Files

A study to be loaded in cBioPortal can basically consist of a directory where all the data files are located. Each *data* file needs a *meta* file that refers to it. Below is an example of the files in such a directory. The format and fields expected for each file are documented at the [File Formats page](File Formats). 

```
dir
|-meta_study.txt
|-meta_cancer_type.txt -> cancer_type.txt
|-meta_clinical.txt -> data_clinical.txt
|-meta_[expression|mutations|CNA|etc] -> data_[expression|mutations|CNA|etc]
```
#### Rules
There are just a few rules to follow:
- meta_study, meta_clinical and respective clinical data file are the only **mandatory** files.
- cancer type files can be mandatory if the study is referring to a new cancer type that is not yet uploaded in the DB.
- meta files can be named anything, as long as it or ends with name 'meta'. E.g. meta_test, meta.test, test.meta are all fine, metal_test, metastudy are wrong.
- data files can be named anything and are referenced by a property `data_filename` set in the meta file. 

## Validating the study

Once all files are in place, you can validate your files [using the dataset validator](Using-the-dataset-validator). You can run this validation standalone or as part of the [metaImport script](Using-the-metaImport-script) which will run the validation and the loading of the data if validation succeeds. 

## Loading Data

The [metaImport script](Using-the-metaImport-script) can be used to run the validation and the loading of the data in one go. It will attempt to load the data if validation succeeds. 

## Removing a Study

To remove a study, the [cbioportalImporter script](Removing-a-study) can be used. 


## Example study

We have provided an example dataset on our [Downloads](TODO) page for use as reference when creating data files.
