The FEMR codebase expects as input a strict subset of the OMOP CDM 5.4 schema: https://ohdsi.github.io/CommonDataModel/cdm54.html

The code will read and process data from as many files as possible and should work with a standard OMOP CDM 5.4 database, but it's also worth noting that a very small subset is often sufficient. This page will document that minimal subset to get FEMR working.

Note that we have a tutorial that generates this minimal subset for MIMIC: https://github.com/som-shahlab/femr/blob/main/tutorials/mimic_etl_tutorial.py

Tables required:

### Concept

https://ohdsi.github.io/CommonDataModel/cdm54.html#CONCEPT

The concept table is a dictionary defining all "concepts" within the database.


You can download an existing one from Athena (click download on https://athena.ohdsi.org/search-terms/start), or you can generate your own. We highly, highly recommend starting with a copy from Athena as that will allow the use of omop ontologies and labeling functions.

The following are the required columns and example data.

standard_concept should be left blank for custom entries.

| concept_id | concept_name | vocabulary_id | standard_concept | concept_code |
|------------|--------------|---------------|------------------|--------------|
| 1          | Non-Hispanic | Ethnicity     |                 | Non-Hispanic |
| 2          | White        | Race          |                 | White        |
| 3          | Male         | Gender        |                 | Male         |
| 10          | Diabetes mellitus         | ICD10CM        |                 |      E08-E13    |

### Person

https://ohdsi.github.io/CommonDataModel/cdm54.html#PERSON

The person table identifies all patients within the dataset with some demographics information.

We require birth date, gender, ethnicity and race. Enter 0 when the value is unknown.

Example dummy data

| person_id | birth_datetime       | gender_concept_id | ethnicity_concept_id | race_concept_id |
|-----------|----------------------|-------------------|----------------------|-----------------|
| 1         | 2023-03-28T21:05:16Z | 3                 | 0                    | 2               |
| 2         | 2023-03-28T21:05:16Z | 4                 | 1                    | 0               |
| 3         | 2023-03-28T21:05:16Z | 3                 | 1                    | 2               |


### Observation

https://ohdsi.github.io/CommonDataModel/cdm54.html#OBSERVATION

The observation table allows the attachment of arbitrary events, with either numeric or string values, to a timeline.
It also supports optional visit_id links.

We require person_id, observation_concept_id, observation_datetime. value_as_string and visit_occurence_id are optional.

Example dummy data

| person_id | observation_datetime| observation_concept_id | value_as_string  | visit_occurence_id |
|-----------|----------------------|-------------------|----------------------|-----------------|
| 1         | 2023-03-28T21:05:16Z | 7                 |                     |                |
| 2         | 2023-03-28T21:05:16Z | 8                | 453.342                    |                |
| 3         | 2023-03-28T21:05:16Z | 9                 | A text value                  |               |

