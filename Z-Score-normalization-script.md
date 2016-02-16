## Introduction

For some data types, when uploading to cBioPortal, it is currently necessary to also provide a z-score transformed version of your input file. This version of the data is used by cBioPortal in e.g. the oncoprint functionality. This is extra z-score input file is needed for the following types:
- mRNA
- RPPA


### How to proceed

cBioPortal expects z-score normalization to take place per gene. You can produce this extra z-score file or let cBioPortal do it for your input files by using `convertExpressionZscores.pl`. Most information that now follows was taken from the comments in `convertExpressionZscores.pl`. We've also added an example of the calculation and example of running the program below.

## The cBioPortal convertExpressionZscores method

Given expression and Copy Number Variation data for a set of samples (patients), generate normalized expression values.

Each **gene** is normalized separately. First, the expression distribution for unaltered copies of the gene is estimated by calculating the mean and variance of the expression values for samples in which the gene is diploid (i.e. value is "0" as reported by [discrete CNA data](File-Formats#discrete-copy-number-data)). We call this the unaltered distribution. If the gene has no diploid samples, then its normalized expression is reported as NA. Otherwise, for every sample, the gene's normalized expression is reported as

```
(r - mu)/sigma
```

where `r` is the raw expression value, and `mu` and `sigma` are the mean and standard deviation of the unaltered distribution, respectively.

## Parameters

`<copy_number_file> <expression_file> <output_file> <normal_sample_suffix> <[min_number_of_diploids]>`

- <copy_number_file> : the [discrete copy number (CNA) file](File-Formats#discrete-copy-number-data) 
- <expression_file> : the [expression (exp) data file](File-Formats#expression-data) **(TODO - log2 data to make sure it is a normal distribution?)**
- <output_file> : the output file to be generated
- <normal_sample_suffix> : use this to identify which of your samples are "normal" samples (if any). E.g. normal TCGA samples have a suffix "-11". Set it to some dummy value, e.g. "NONE", if you have no normal samples in your data.

## convertExpressionZscores Transformation Algorithm 

Input: [discrete copy number (CNA)](File-Formats#discrete-copy-number-data) and [expression (exp)](File-Formats#expression-data) files

```
    for each gene{
       identify diploid cases in CNA
       obtain mean and sd of exp of diploid cases
       for each case{
          zScore <- (value - mean)/sd
       }
    }
```

## Implementation

```
    read CNA: build hash geneCopyNumberStatus: gene -> Array of (caseID, value ) pairs
    read exppression: skip normal cases;
    for each gene{
      get mean and s.d. of elements of diploids
      get zScore for each case
    }
```
## <span class="s1">Example Calculation</span>

<div class="table-wrap">

<table class="confluenceTable">

<tbody>

<tr>

<td class="confluenceTd">

**Hugo_Symbol**

</td>

<td class="confluenceTd">

**Entrez_Gene_Id**

</td>

<td class="confluenceTd">

**A1-A0SD-01**

</td>

<td class="confluenceTd">

**A1-A0SE-01**

</td>

<td class="confluenceTd">

**A1-A0SH-01**

</td>

<td class="confluenceTd">

**A1-A0SJ-01**

</td>

<td class="confluenceTd">

**A1-A0SK-01**

</td>

<td class="confluenceTd">

**A1-A0SM-01**

</td>

<td class="confluenceTd">

**A1-A0SO-01**

</td>

<td class="confluenceTd">

**A1-A0SP-01**

</td>

<td class="confluenceTd">

**A2-A04N-01**

</td>

<td class="confluenceTd">

**A2-A04P-01**

</td>

<td class="confluenceTd">

**A2-A04Q-01**

</td>

<td class="confluenceTd">

**A2-A04R-01**

</td>

<td class="confluenceTd">

**A2-A04T-01**

</td>

<td class="confluenceTd">

**A2-A04U-01**

</td>

<td class="confluenceTd">

**A2-A04V-01**

</td>

<td class="confluenceTd">

**A2-A04W-01**

</td>

<td class="confluenceTd">

**A2-A04X-01**

</td>

<td class="confluenceTd">

**A2-A04Y-01**

</td>

</tr>

<tr>

<td class="confluenceTd">

**RPS11 Expr**

</td>

<td class="confluenceTd">

6205

</td>

<td class="confluenceTd">

0.765

</td>

<td class="confluenceTd">

0.716

</td>

<td class="confluenceTd">

0.417125

</td>

<td class="confluenceTd">

0.115

</td>

<td class="confluenceTd">

0.492875

</td>

<td class="confluenceTd">

-0.525

</td>

<td class="confluenceTd">

-0.169

</td>

<td class="confluenceTd">

0.396

</td>

<td class="confluenceTd">

0.50475

</td>

<td class="confluenceTd">

0.400875

</td>

<td class="confluenceTd">

0.393125

</td>

<td class="confluenceTd">

0.9165

</td>

<td class="confluenceTd">

0.627125

</td>

<td class="confluenceTd">

0.337125

</td>

<td class="confluenceTd">

0.705

</td>

<td class="confluenceTd">

0.16425

</td>

<td class="confluenceTd">

0.325

</td>

<td class="confluenceTd">

0.11175

</td>

</tr>

<tr>

<td class="confluenceTd">

**RPS11 CNA**

</td>

<td class="confluenceTd">

6205

</td>

<td class="confluenceTd">

0

</td>

<td class="confluenceTd">

0

</td>

<td class="confluenceTd">

0

</td>

<td class="confluenceTd">

1

</td>

<td class="confluenceTd">

1

</td>

<td class="confluenceTd">

0

</td>

<td class="confluenceTd">

-1

</td>

<td class="confluenceTd">

0

</td>

<td class="confluenceTd">

0

</td>

<td class="confluenceTd">

2

</td>

<td class="confluenceTd">

0

</td>

<td class="confluenceTd">

0

</td>

<td class="confluenceTd">

1

</td>

<td class="confluenceTd">

-1

</td>

<td class="confluenceTd">

0

</td>

<td class="confluenceTd">

0

</td>

<td class="confluenceTd">

-1

</td>

<td class="confluenceTd">

0

</td>

</tr>

</tbody>

</table>

</div>

<span class="s1">Calculate mean and stdev where CNA is 0 (=diploid): </span>

<div class="table-wrap">

<table class="confluenceTable">

<tbody>

<tr>

<td class="confluenceTd">

**Diploid avg**

</td>

<td class="confluenceTd">

**Diploid std**

</td>

</tr>

<tr>

<td class="confluenceTd">

0.414954545454545

</td>

<td class="confluenceTd">

0.399504498851105

</td>

</tr>

</tbody>

</table>

</div>

Calculate the z-scores:

<div class="table-wrap">

<table class="confluenceTable">

<tbody>

<tr>

<td class="confluenceTd">

**Hugo_Symbol**

</td>

<td class="confluenceTd">

**Entrez_Gene_Id**

</td>

<td class="confluenceTd">

**A1-A0SD-01**

</td>

<td class="confluenceTd">

**A1-A0SE-01**

</td>

<td class="confluenceTd">

**A1-A0SH-01**

</td>

<td class="confluenceTd">

**A1-A0SJ-01**

</td>

<td class="confluenceTd">

**A1-A0SK-01**

</td>

<td class="confluenceTd">

**A1-A0SM-01**

</td>

<td class="confluenceTd">

**A1-A0SO-01**

</td>

<td class="confluenceTd">

**A1-A0SP-01**

</td>

<td class="confluenceTd">

**A2-A04N-01**

</td>

<td class="confluenceTd">

**A2-A04P-01**

</td>

<td class="confluenceTd">

**A2-A04Q-01**

</td>

<td class="confluenceTd">

**A2-A04R-01**

</td>

<td class="confluenceTd">

**A2-A04T-01**

</td>

<td class="confluenceTd">

**A2-A04U-01**

</td>

<td class="confluenceTd">

**A2-A04V-01**

</td>

<td class="confluenceTd">

**A2-A04W-01**

</td>

<td class="confluenceTd">

**A2-A04X-01**

</td>

<td class="confluenceTd">

**A2-A04Y-01**

</td>

</tr>

<tr>

<td class="confluenceTd">

**RPS11 Expr Output**

</td>

<td class="confluenceTd">

6205

</td>

<td class="confluenceTd">

0.8762

</td>

<td class="confluenceTd">

0.7535

</td>

<td class="confluenceTd">

0.0054

</td>

<td class="confluenceTd">

-0.7508

</td>

<td class="confluenceTd">

0.1950

</td>

<td class="confluenceTd">

-2.3528

</td>

<td class="confluenceTd">

-1.4617

</td>

<td class="confluenceTd">

-0.0474

</td>

<td class="confluenceTd">

0.2248

</td>

<td class="confluenceTd">

-0.0352

</td>

<td class="confluenceTd">

-0.0546

</td>

<td class="confluenceTd">

1.2554

</td>

<td class="confluenceTd">

0.5311

</td>

<td class="confluenceTd">

-0.1948

</td>

<td class="confluenceTd">

0.7260

</td>

<td class="confluenceTd">

-0.6275

</td>

<td class="confluenceTd">

-0.2252

</td>

<td class="confluenceTd">

-0.7590

</td>

</tr>

</tbody>

</table>

</div>

<span class="s1">Note: this implies that your full dataset does not have average=0, std=1</span>

## Running the script


To run the script type the following commands when in the folder `<your_cbioportal_dir>/core/src/main/scripts/importer`: 

```
 export PORTAL_HOME=<your_cbioportal_dir>
```

and then 

```
./convertExpressionZscores.pl <copy_number_file> <expression_file> <output_file> <normal_sample_suffix> <[min_number_of_diploids]>
```

#### Example:

```
./convertExpressionZscores.pl -s ../../../test/scripts/test_data/study_es_0/data_CNA.txt ../../../test/scripts/test_data/study_es_0/data_expression_median.txt data_expression_ZSCORES.txt
```


