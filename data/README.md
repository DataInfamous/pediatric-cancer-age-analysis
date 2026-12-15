# Dataset

This folder contains the dataset used for the pediatric cancer age incidence analysis.

## Source

The data comes from the **Pediatric Cancer Knowledgebase (PeCan)**.

PeCan is an integrated resource developed by St. Jude Children's Research Hospital that provides genomic and clinical data on pediatric cancers.

PeCan Portal  
https://pecan.stjude.cloud

## File

PeCan_sample_info_20260312.xlsx (exported March 12, 2026)

The data file is not included in this repository. PeCan data belongs to
St. Jude Children's Research Hospital and is provided for research use
under the St. Jude Cloud terms. To reproduce the analysis:

1. Go to https://pecan.stjude.cloud and download the sample info export.
2. Save it in this `data/` folder as `PeCan_sample_info_20260312.xlsx`
   (or update the file name in the notebook).

A newer export may give slightly different counts than the README.

This file contains clinical metadata for pediatric tumor samples including:

- diagnosis_subtype_name
- diagnosis_subtype_code
- age_at_diagnosis_yrs
- subtype_biomarkers

## Citation

Zhang, J., Walsh, M. F., Wu, G., Edmonson, M. N., Gruber, T. A., Easton, J., et al. (2015).  
Germline mutations in predisposition genes in pediatric cancer.  
New England Journal of Medicine, 373(24), 2336–2346.

Downing, J. R., Wilson, R. K., Zhang, J., Mardis, E. R., Pui, C. H., Ding, L., et al. (2012).  
The Pediatric Cancer Genome Project.  
Nature Genetics, 44(6), 619–622.
