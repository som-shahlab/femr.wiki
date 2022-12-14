Size of full STARR OMOP dump: `som-rit-phi-starr-prod.starr_omop_cdm5_deid_2022_12_03`

**Size (.csv.gz)**|**Table**
:-----:|:-----:
386G|Total (all tables)
138G|observation
136G|note
79G|measurement
14G|drug\_exposure
6.6G|procedure\_occurrence
5.6G|condition\_occurrence
3.6G|visit\_occurrence
1.1G|condition\_era
694M|drug\_era
594M|concept\_ancestor
430M|concept\_relationship
380M|visit\_detail
361M|fact\_relationship
240M|concept
71M|concept\_synonym
58M|observation\_period
55M|person
48M|payer\_plan\_period
27M|drug\_strength
26M|location
20M|device\_exposure
3.2M|provider
240K|death
56K|care\_site
20K|relationship
12K|vocabulary
12K|concept\_class
8.0K|specimen
8.0K|source\_to\_concept\_map
8.0K|note\_nlp
8.0K|metadata
8.0K|dose\_era
8.0K|domain
8.0K|cost
8.0K|cohort\_definition
8.0K|cohort\_attribute
8.0K|cohort
8.0K|cdm\_source
8.0K|attribute\_definition


Size of 1% extract: `som-rit-phi-starr-prod.starr_omop_cdm5_deid_1pcent_2022_12_03`

**Size (.csv.gz)**|**Table**
:-----:|:-----:
4.9G|Total (all tables)
1.4G|observation
1.3G|note
754M|measurement
594M|concept\_ancestor
430M|concept\_relationship
240M|concept
103M|drug\_exposure
71M|concept\_synonym
49M|procedure\_occurrence
41M|condition\_occurrence
29M|visit\_occurrence
27M|drug\_strength
26M|location
7.6M|condition\_era
5.0M|drug\_era
3.8M|visit\_detail
3.6M|fact\_relationship
3.2M|provider
732K|person
704K|observation\_period
528K|payer\_plan\_period
216K|device\_exposure
56K|care\_site
20K|relationship
12K|vocabulary
12K|concept\_class
8.0K|specimen
8.0K|source\_to\_concept\_map
8.0K|note\_nlp
8.0K|metadata
8.0K|dose\_era
8.0K|domain
8.0K|death
8.0K|cost
8.0K|cohort\_definition
8.0K|cohort\_attribute
8.0K|cohort
8.0K|cdm\_source
8.0K|attribute\_definition

Note: To generate these tables, `cd` into the parent directory of your STARR OMOP dump and run `du -h . | sort -rh`