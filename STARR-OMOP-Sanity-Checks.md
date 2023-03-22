# STARR OMOP Sanity Checks

Statistics from STARR OMOP `som-rit-phi-starr-prod.starr_omop_cdm5_deid_2023_02_08`.

Total # of...

* Unique patients: **3,668,615 patients**
```
SELECT COUNT(*) FROM `som-rit-phi-starr-prod.starr_omop_cdm5_deid_2023_02_08.person`
```
* Unique patients with an in-patient visit: **246,357 patients**
```
SELECT COUNT(DISTINCT(person_id)) FROM `som-rit-phi-starr-prod.starr_omop_cdm5_deid_2023_02_08.visit_occurrence` 
-- Get "Visit/IP" events
WHERE visit_concept_id=9201 
-- Filter out visits that occur at a single point in time
AND visit_start_DATETIME < visit_end_DATETIME
```
* Unique patients with an out-patient visit: **1,060,684 patients**
```
SELECT COUNT(DISTINCT(person_id)) FROM `som-rit-phi-starr-prod.starr_omop_cdm5_deid_2023_02_08.visit_occurrence` 
-- Get "Visit/OP" events
WHERE visit_concept_id=9202
-- Filter out visits that occur at a single point in time
AND visit_start_DATETIME < visit_end_DATETIME
```
* In-patient visits: **354,077 visits**
```
SELECT COUNT(*) FROM `som-rit-phi-starr-prod.starr_omop_cdm5_deid_2023_02_08.visit_occurrence` 
-- Get "Visit/IP" events
WHERE visit_concept_id=9201 
-- Filter out visits that occur at a single point in time
AND visit_start_DATETIME < visit_end_DATETIME
```
* Outpatient visits: **8,656,948 visits**
```
SELECT COUNT(*) FROM `som-rit-phi-starr-prod.starr_omop_cdm5_deid_2023_02_08.visit_occurrence` 
-- Get "Visit/OP" events
WHERE visit_concept_id=9202
-- Filter out visits that occur at a single point in time
AND visit_start_DATETIME < visit_end_DATETIME
```
* Deaths: **37,192** total deaths (all of these are referred to as "inhospital mortality" aka "inpatient mortality", and all of them have a NULL value for `death_DATETIME` -- use `death_DATE` instead)
```
SELECT COUNT(*) FROM `som-rit-phi-starr-prod.starr_omop_cdm5_deid_2023_02_08.death`
```
* Deaths during inpatient visit: **3,731** deaths (i.e. "inpatient mortality")
```
SELECT d.person_id, vo.visit_start_DATETIME, d.death_DATE, vo.visit_end_DATETIME, vo.visit_concept_id
FROM `som-rit-phi-starr-prod.starr_omop_cdm5_deid_2023_02_08.death` as d
  LEFT JOIN `som-rit-phi-starr-prod.starr_omop_cdm5_deid_2023_02_08.visit_occurrence` as vo
    ON vo.person_id = d.person_id
-- Get "Visit/IP" events
WHERE vo.visit_concept_id = 9201
-- Filter out visits that occur at a single point in time
AND visit_start_DATETIME < visit_end_DATETIME
-- Ensure that death occurs during visit
AND vo.visit_start_DATETIME <= d.death_DATE AND d.death_DATE <= vo.visit_end_DATETIME
```


# Terms

All of the deaths in the STARR OMOP dataset are "in-hospital" aka "in-patient" mortality. They are not all-cause, b/c all-cause requires linkage to the Social Security Death Index (which we don't do).