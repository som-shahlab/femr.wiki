# FEMR Pipeline Details
This document is a comprehensive guide that explains the entire pipeline we use in the Shahlab to train foundation models on structured EHR data. It also enlists the major differences between FEMR version 1 and FEMR version 2. Towards the end, we explore some alternatives to FEMR and discuss their pros and cons. 

## Table of Contents
1. [Data Flow and Processes](#data-flow-and-processes)
2. [Differences Between FEMR v1 and FEMR v2](#differences-between-femr-v1-and-femr-v2)
3. [Alternatives to FEMR](#alternatives-to-femr)

## Data Flow and Processes

![Workflow Diagram](https://github.com/som-shahlab/hf_ehr/blob/main/assets/femr.png)

### Clarity to OMOP CDM v 5.3:

**Clarity:** This step involves extracting patient data from the Clarity database, which is a comprehensive data warehouse used for reporting and analytics.

**Done by Research IT:** The extraction and initial processing of data from Clarity are performed by the Research IT team. The data is then converted into the OMOP Common Data Model (CDM) version 5.3 format, a standardized data model designed to enable the systematic analysis of disparate observational databases.

### OMOP CDM v 5.3 to Patient Timeline:

The standardized data in the OMOP CDM format is further processed to create a patient timeline, which organizes the data chronologically for each patient. For FEMR v1, this is carried out using [FEMRDataset()](https://github.com/som-shahlab/hf_ehr/blob/66267949f72323a2dbf719f19c1322884b5b519f/hf_ehr/data/datasets.py#L224) and for FEMR v2, it is carried out using MEDS.


## Differences Between FEMR v1 and FEMR v2

|                        | Femr v1                      | Femr v2                                               |
|------------------------|------------------------------|-------------------------------------------------------|
|  **ETL**                       | - Perform joins on patients using the relational tables in STARR | - Perform joins on patients using the relational tables in STARR                  |
|                        | - <u>**Transforms**</u> source codes to concept codes |  - <u>**Retains**</u> original source codes                                     |
|                        | - Perform 6 data transformations like `Move billing codes to the end of each visit`, `Move all events to after the birth of a patient` etc. They can be found [here](https://github.com/som-shahlab/femr/blob/41409742b9f7166ac781e8225d84c1dfac6b81e5/src/femr/transforms/stanford.py) |   |                                                     |
| **MEDS**               | - There is <u>**NO**</u> support in v1 to convert OMOP to MEDS format.                         | - Converts OMOP to MEDS data format using <u>**meds_etl_omop**</u> (found [here](https://github.com/som-shahlab/femr/tree/main?tab=readme-ov-file#stanford-starr-omop-data)) and adds transformations like 'moving billing codes to the end of the day`  using <u>**femr_stanford_omop_fixer**</u>                            |
| **Featurization**      | - **Count Featurizer** - Same as FEMR v2        | - **Count Featurizer** - Converts patient codes into a sparse vector **v** of length **l** where  **v_i** is the frequency of code i. It can be found [here](https://github.com/som-shahlab/femr/blob/41409742b9f7166ac781e8225d84c1dfac6b81e5/src/femr/featurizers/featurizers.py#L168)                                                    |
|     | -  **Age Featurizer** - Same as FEMR v2     | - **Age Featurizer** - Returns the age of the patient at each label. It can be found [here](https://github.com/som-shahlab/femr/blob/41409742b9f7166ac781e8225d84c1dfac6b81e5/src/femr/featurizers/featurizers.py#L27)                                                      |
| **Labels**             | - Uses a custom `Label` class that returns prediction timestamp and label value (similar to FEMR v2) but not the patient id. It can be found [here](https://github.com/som-shahlab/femr/blob/b8d7d25154166a82e293c11bd2c1e1ef9160c11b/src/femr/labelers/core.py#L53)          | - Uses the MEDS schema to define labels which also include the patient id. It can be found [here](https://github.com/Medical-Event-Data-Standard/meds/blob/main/src/meds/schema.py)                                          |
| **Splits**             | - Performs Train/Validation/Test splits using `get_patient_splits_by_idx`. It can be found [here](https://github.com/som-shahlab/ehrshot-benchmark/blob/f234515cf3da5322eb173df76c4f28fc7e979a3a/ehrshot/utils.py#L206)  | - Train-Test split based on `generate_hash_split`. It can be found [here](https://github.com/som-shahlab/femr/blob/41409742b9f7166ac781e8225d84c1dfac6b81e5/src/femr/splits.py#L15)                                    |
| **Ontology**      | - Same as FEMR v2         | - From the [Athena](https://athena.ohdsi.org/search-terms/start) ontology CONCEPT.csv, codes are generated as: `vocabulary_id / concept_code` followed by their textual definition stored in `concept_name`                                              |
| **Ease of Build**      | - Hard to build due to lots of complex dependencies                             | - Lots of bugs and performance issues in terms of speed                           |


## Alternatives to FEMR
There is a python package called [PyHealth](https://pyhealth.readthedocs.io/en/latest/) for training Foundation Models on EHR. But Michael ran some benchmarking tests last year and it was painfully slow because it uses pandas dataframes under the hood. Maybe using [polars](https://pola.rs/) would speed up the package. Here are the preliminary results from [Michael's analysis](https://docs.google.com/document/d/1yzZWnx-f_lO2l_Ai2WdZ0SNHrjOdft-c3LkY60jb4s8/edit#heading=h.opihaup40t5n). 