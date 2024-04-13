The following are the canonical paths for where you can find meds extracts:

On shahlab-compute: /labs/shahlab/datasets/ehr_ml_extracts/meds_extracts

On GCP: gs://extract_backups/

All MEDS extract have the following naming schema starr_omop_cdm5_confidential_${TYPE}_${DATE}_extract

TYPE is the name of the extract (1pcent indication a 1% extract, lite indicates no text) and DATE is the official STARR-OMOP version date.

Currently, we only have one set of extracts:
starr_omop_cdm5_confidential_2024_03_08_extract and starr_omop_cdm5_confidential_lite_2024_03_24_extract which are our V1 MEDS extracts.
