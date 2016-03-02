## Development, debugging and maintenance mode using cbioportalImporter
For developers and specific testing and maintenance purposes, an extra script, cbioportalImporter.py, is available which imports data regardless of validation results and includes extra functionality, such as deleting a study. 

###Running the cbioportalImporter script
To run the importer type the following commands when in the folder `<your_cbioportal_dir>/core/src/main/scripts/importer`: 

```
export PORTAL_HOME=<your_cbioportal_dir>
```

and then run the following command:
```
./cbioportalImporter.py
```
This will tell you the parameters you can use: 

```
usage: cbioportalImporter.py [-h] [-c COMMAND] [-s STUDY_DIRECTORY]
                             [-jar JAR_PATH] [-meta META_FILENAME]
                             [-data DATA_FILENAME]
```
- -h : (optional) show the metaImport help, which explains the available flags
- -c : (optional) command for import of a single file. Can be:
   * import-cancer-type
   * import-study
   * import-study-data
   * import-case-list
   * remove-study
- -s : (optional) point this to the folder where your data files are found
- -jar : (optional) path to cBioPortal's core jar file
- -meta : (optional) meta file name (including the path)
- -data : (optional) deprecated. Available for backwards compatibility. The filename should be specified as an attribute in the meta file.

### Importing a complete study automatically
To import a complete study run: 
```
./cbioportalImporter.py -s <path to study directory>
```

#### Example:
```
./cbioportalImporter.py -s ../../../test/scripts/test_data/study_es_0/
```

### Importing a complete study manually
To import a complete study manually, you will need the following commands:

First, create the study using
```
./cbioportalImporter.py -c import-study -meta <path to study directory>/<name of meta file>
```
The meta file has to contain the study information.

Next, import your data file(s): 
```
./cbioportalImporter.py -c import-study-data -meta <path to study directory>/<name of meta file>
```
Your first data file should always be the clinical data!

Finally, after you've imported all data, import your case lists:
```
./cbioportalImporter.py -c import-case-list ??
```

#### Example:
```
./cbioportalImporter.py -c import-study -meta <path to study directory>/<name of meta file>
./cbioportalImporter.py -c import-study-data -meta <path to study directory>/<name of meta file>
./cbioportalImporter.py -c import-case-list ??
```

### Deleting a study
To remove a study run: 
```
./cbioportalImporter.py -c remove-study ??
```

#### Example:
```
./cbioportalImporter.py -c remove-study ??
```

