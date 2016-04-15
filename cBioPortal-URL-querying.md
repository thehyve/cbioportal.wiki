On this page we aim to describe the necessary parameters in cBioPortal's URL to:

1. See the homepage
2. Query a study, resulting in the oncoprint page
3. Query a study, resulting in the mutations page

In order to support a large number of sample identifiers and genes, the POST method should be used.

The following parameters should be provided:

**cancer_study_id**
* Description: Used to identify the study in cBioPortal
* Values: \<study_id\>
* Example: cancer_study_id=brca

**cancer_study_id**
* Description: Used to identify the study in cBioPortal
* Values: \<study_id\>
* Example: cancer_study_id=acc_tcga

**genetic_profile_ids_PROFILE_MUTATION_EXTENDED**
* Description: Used to identify the mutations profile in cBioPortal
* Values: \<profile_id\>
* Example: genetic_profile_ids_PROFILE_MUTATION_EXTENDED=acc_tcga_mutations

**case_set_id**
* Description: Used to determine which case list to use or whether to use a custom set of case identifiers
* Values:   
   * When interested in all samples in the study, use `<study_id>_all`
   * When interested in a set of samples or patients, set to `-1`
* Example: case_set_id=acc_tcga_all

**case_ids**
* Description: Used to describe the case identifiers
* Values: 
   * When interested in all samples, this parameter is not necessary, or the value should be left empty
   * When interested in a set of samples, separate them by a '+', e.g. SAMPLE1+SAMPLE2
   * When interested in a set of patients, separate them by a '+', e.g. PATIENT1+PATIENT2
* Example case_ids=SAMPLE1+SAMPLE2

**patient_case_select**
* Description: 
* Values: 
   * When interested in all samples or in a set of samples, set to `sample`
   * When interested in a set of patients, set to `patient`
* Example: patient_case_select=sample

**gene_set_choice**
* Description: Decides whether to use a predefined gene list or a custom gene list
* Values: `user-defined-list`
* Example: gene_set_choice=user-defined-list

**gene_list**
* Description: List of genes to use in the query. This parameter is not necessary if a predefined gene set is used
* Values: List separated by a '+'
* Example: ZFPM1+MUC5B

**tab_index**
* Description: Set to `tab_visualize`, which is the main results tab with the oncoprint
* Values: `tab_visualize`
* Example: tab_index=tab_visualize

**Action**
* Description: Decides whether to show the oncoprint or the mutation details view. 
* Values:
   * Set to `Submit` to show oncoprint as result page
   * Set to `Submit#mutation_details` to show the mutations tab 
* Example: Action=Submit

Example of complete URL:
http://www.cbioportal.org/index.do?cancer_study_id=acc_tcga&genetic_profile_ids_PROFILE_MUTATION_EXTENDED=acc_tcga_mutations&data_priority=0&case_set_id=acc_tcga_all&case_ids=&patient_case_select=sample&gene_set_choice=user-defined-list&gene_list=ZFPM1+MUC5B&tab_index=tab_visualize&Action=Submit

http://www.cbioportal.org/index.do?cancer_study_id=acc_tcga&genetic_profile_ids_PROFILE_MUTATION_EXTENDED=acc_tcga_mutations&data_priority=0&case_set_id=acc_tcga_all&case_ids=&patient_case_select=sample&gene_set_choice=user-defined-list&gene_list=ZFPM1+MUC5B&tab_index=tab_visualize&Action=Submit


http://www.cbioportal.org/index.do?cancer_study_id=acc_tcga&genetic_profile_ids_PROFILE_MUTATION_EXTENDED=acc_tcga_mutations&data_priority=0&case_set_id=-1&case_ids=TCGA-OR-A5LT-01+TCGA-OR-A5LS-01&patient_case_select=sample&gene_set_choice=user-defined-list&gene_list=ZFPM1+MUC5B&tab_index=tab_visualize&Action=Submit

http://www.cbioportal.org/index.do?cancer_study_id=acc_tcga&genetic_profile_ids_PROFILE_MUTATION_EXTENDED=acc_tcga_mutations&data_priority=0&case_set_id=-1&case_ids=TCGA-OR-A5LS&patient_case_select=patient&gene_set_choice=user-defined-list&gene_list=ZFPM1+MUC5B&tab_index=tab_visualize&Action=Submit

TCGA-OR-A5LT-01 TCGA-OR-A5LS-01 TCGA-OR-A5LR-01 TCGA-OR-A5LP-01 TCGA-OR-A5LO-01 TCGA-OR-A5LN-01 TCGA-OR-A5LM-01 TCGA-OR-A5LL-01 TCGA-OR-A5LK-01

## Home Page
No parameters can be provided. 

### Example
```
http://www.cbioportal.org/
```


http://www.cbioportal.org/index.do?cancer_study_id=acc_tcga&genetic_profile_ids_PROFILE_MUTATION_EXTENDED=acc_tcga_mutations&data_priority=0&case_set_id=acc_tcga_all&case_ids=&patient_case_select=sample&gene_set_choice=user-defined-list&gene_list=ZFPM1+MUC5B&tab_index=tab_visualize&Action=Submit




cancer_study_list=acc_tcga&
&RPPA_SCORE_THRESHOLD=2.0