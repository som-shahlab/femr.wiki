# FEMR Pipeline Details
This document is a comprehensive guide that explains the entire pipeline we use in the Shahlab to train foundation models on structured EHR data. It also enlists the major differences between FEMR version 1 and FEMR version 2. Towards the end, we explore some alternatives to FEMR and discuss their pros and cons. 

## Table of Contents
1. [Data Flow and Processes](#data-flow-and-processes)
2. [Differences Between FEMR v1 and FEMR v2](#differences-between-femr-v1-and-femr-v2)
3. [Alternatives to FEMR](#alternatives-to-femr)

## Data Flow and Processes
Insert the image here. Explain the process


## Differences Between FEMR v1 and FEMR v2

|                        | Femr v1                      | Femr v2                                               |
|------------------------|------------------------------|-------------------------------------------------------|
| **ETL**                |                              |                                                       |
|                        | - Perform joins on patients using the relational tables in STARR | - Perform joins on patients using the relational tables in STARR                  |
|                        | - <u>**Transforms**</u> source codes to concept codes |  - <u>**Retains**</u> original source codes                                     |
|                        | - Other transformations like 'moving billing codes to the end of the day` |   |                                                     |
| **MEDS**               | - There is <u>**NO**</u> support in v1 to convert OMOP to MEDS format.                         | - Converts OMOP to MEDS data format using <u>**meds_etl_omop**</u> and adds transformations like 'moving billing codes to the end of the day`  using <u>**femr_stanford_omop_fixer**</u>                            |
| **Code Featurization**      | - Converts patient codes into a sparse vector **v** of length **l** where  **v_i** is the frequency of code i           | - Same as FEMR v1                                                     |
| **Labels**             | - Uses a custom `Label` class that returns prediction timestamp and label value (similar to FEMR v2) but not the patient id.           | - Uses the MEDS schema to define labels which also include the patient id.                                           |
| **Splits**             | Performs Train/Validation/Test splits using `get_patient_splits_by_idx`  | Train-Test split based on `generate_hash_split`                                    |
|                        |                              | Generate hash split                                   |
| **K.G Traversal**      | Ontology maps Athena         | Same                                                  |
|                        | to codes and vocab/codes     |                                                       |
| **Ease of Build**      |                              | Performance issues (speed)                            |
| **Tokenizer**          | Model-Based featurization    | Model-specific                                        |
