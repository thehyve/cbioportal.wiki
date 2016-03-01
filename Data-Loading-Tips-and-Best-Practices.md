Here we describe some Tips and Best Practices.

## Effect of cBioPortal on validation
When validating data, you can decide against which server to validate your data with the -u flag. The selected server can have a significant effect on the validation results in the following ways:

1. Genes may or may not be available on a specific server
2. Clinical data and its description may vary per server
3. ...

It is advised to use the server where you plan on upload your data as validation server. 

## GISTIC 2.0 without a markerfile
Running GISTIC 2.0 requires two input files: 

1. A segmentation file, which contains the segmented data 
2. A marker file, which identifies the marker names and positions of the markers in the original dataset (before segmentation). 

In some cases the marker file may not be available. Your can create one as follows:
Using your segmentation file, create a line for each start and end position. E.g. if your seg file contains

Sample | Chrom | Start | Stop | #Mark | Seg.CN
--- | --- | --- | --- | --- | ---
S1 | 1 | 61735 | 77473 | 10 | -0.1234 

In your markerfile this becomes

Marker Name | Chrom | Pos
--- | --- | ---
S1 | 1 | 61735
S1 | 1 | 77473
