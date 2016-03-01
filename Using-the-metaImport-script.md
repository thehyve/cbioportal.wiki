## Importing Data into cBioPortal
The metaImport script should be used to automate the process of validating and loading datasets. It also has some nice features like an extra option to only load datasets that completely pass validation (i.e. with no errors, while warnings can be explicitly allowed by the user). 

####Running the metaImport Script
To run the metaImport script first go to the importer folder
`<your_cbioportal_dir>/core/src/main/scripts/importer` 
and then run the following command:
```
./metaImport.py
```
This will tell you the parameters you can use: 
```
usage: metaImport.py [-h] -s STUDY_DIRECTORY
                     [-u URL_SERVER | -p PORTAL_INFO_DIR] -jar JAR_PATH
                     [-html HTML_TABLE] [-v] [-o]
metaImport.py: error: argument -s/--study_directory is required
```
- -s : point this to the folder where your data files are found
- -h : (optional) show the metaImport help, which explains the available flags
- jar : (optional) path to cBioPortal's core jar file
- -html : (optional) name of the html report file to be generated. Needs the dependencies mentioned above to be installed first 
- -v : (optional) verbose, print out all messages. By default, this option is not set.
- -o : (optional) ignore warnings and continue import in spite of them. 

_**TODO: update this part when new metaImport is available**_

#### Example:
```
./metaImport.py -s ../../../test/scripts/test_data/study_es_0/
```

_**TODO: test this example?**_

## Development / debugging mode
For developers and specific testing purposes, an extra script, cbioportalImporter.py, is available which imports data regardless of validation results. 

####Running the cbioportalImporter script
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

To import a complete study run: 
```
./cbioportalImporter.py -s <path to study directory>
```

#### Example:
```
./cbioportalImporter.py -s ../../../test/scripts/test_data/study_es_0/
```


