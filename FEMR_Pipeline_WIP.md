# FEMR Pipeline Details
This document is a comprehensive guide that explains the entire pipeline we use in the Shahlab to train foundation models on structured EHR data. It also enlists the major differences between FEMR version 1 and FEMR version 2. Towards the end, we explore some alternatives to FEMR and discuss their pros and cons. 

## Table of Contents
1. [Data Flow and Processes](#data-flow-and-processes)
2. [Differences Between FEMR v1 and FEMR v2](#differences-between-femr-v1-and-femr-v2)
3. [Alternatives to FEMR](#alternatives-to-femr)

## Data Flow and Processes
Insert the image here. Explain the process

## Differences Between FEMR v1 and FEMR v2

|                        | Femr v1                      | Femr v2                                               | ACE                                        |
|------------------------|------------------------------|-------------------------------------------------------|--------------------------------------------|
| Join the tables        | 1. Inner Join/Age            | Transformation (keep source codes ?)                  |                                            |
|                        | 2. Transformation            |                                                       |                                            |
| ETL                    | -> ETL                       | -> Transformation (Meds_ETL_OMOP to OMOP MGMT)        | Meds_ETL_OMOP                              |
|                        |                              | Transformation with visits at the end                 |                                            |
| MEDS                   | N/A                          | Meds_ETL_OMOP                                         |                                            |
| Factorization          | finray/featurizer            | Same as v1                                            |                                            |
|                        | -> Age featurizer            |                                                       |                                            |
|                        | -> Count featurizer          |                                                       |                                            |
|                        | -> Sparse vector             |                                                       |                                            |
| Labels                 | Timestamp & value            | Same as v1                                            |                                            |
| Splits                 | Train/Val/Test in FERSHOT    | Train-Test split                                      | Similar to operation but different format |
|                        |                              | Generate hash split                                   |                                            |
| K.G Traversal          | Ontology maps Athena         | Same                                                  |                                            |
|                        | to codes and vocab/codes     |                                                       |                                            |
| Ease of Build          |                              | Performance issues (speed)                            |                                            |
| Tokenizer              | Model-Based featurization    | Model-specific                                        |                                            |

