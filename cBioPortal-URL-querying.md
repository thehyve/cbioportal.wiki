On this page we aim to describe the necessary parameters in cBioPortal's URL to:

1. See the homepage
2. Query a study, resulting in the oncoprint page
3. Query a study, resulting in the mutations page

In order to support a large number of sample identifiers and genes, the POST method should be used.

The following parameters should be provided:

* cancer_study_id=\<study_id\>
   * Used to identify the study
* genetic_profile_ids_PROFILE_MUTATION_EXTENDED=\<profile_id\>
   * Used to select the mutations profile
* case_set_id=\<study_id\>_all OR -1
   * When interested in all samples in the study, use \<study_id\>_all
   * When interested in a set of samples or patients, set to -1
* case_ids=\<List of samples or patients\>
   * When interested in all samples, this parameter is not necessary, or the value should be left empty
   * When interested in a set of samples, separate them by a '+', e.g. SAMPLE1+SAMPLE2
   * When interested in a set of patients, separate them by a '+', e.g. PATIENT1+PATIENT2
* patient_case_select=sample OR patient
   * When interested in all samples or in a set of samples, set to 'sample'
   * When interested in a set of patients, set to 'patient'
* gene_set_choice=user-defined-list
   * Set to 'user-defined-list' to be able to manually set your genes in gene_list
* gene_list=\<List of genes\>
   * List of genes to use in the query, separated by a '+', e.g. ZFPM1+MUC5B
* tab_index=tab_visualize
   * Set to 'tab_visualize', which is the main results tab with the oncoprint
* Action=\<action\>
   * Set to 'Submit' to show oncoprint as result page
   * Set to 'Submit#mutation_details' to show the mutations tab 



* data_priority=0
   * 

http://www.cbioportal.org/index.do?cancer_study_id=acc_tcga&genetic_profile_ids_PROFILE_MUTATION_EXTENDED=acc_tcga_mutations&data_priority=0&case_set_id=acc_tcga_all&case_ids=&patient_case_select=sample&gene_set_choice=user-defined-list&gene_list=ZFPM1+MUC5B&tab_index=tab_visualize&Action=Submit




cancer_study_list=acc_tcga&
&RPPA_SCORE_THRESHOLD=2.0
