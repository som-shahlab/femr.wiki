Filtering events by `event.omop_table == "visit_occurrence"` results in visits that have higher overlap than using `event.omop_table == "visit_detail"`:

![image](https://user-images.githubusercontent.com/5491790/213680643-b268dcb6-db37-415e-bd73-0297676be83c.png)

![image](https://user-images.githubusercontent.com/5491790/213680631-6e39a427-bd15-4eab-9c94-e49922e46d28.png)


Within **starr_omop_cdm5_deid_2022_08_10**...

* There are a total of 1,519,789 unique entries in the `visit_occurrence` table with concept code = 'Visit/IP'.
  * Of these, a total of 1,188,178 unique entries have `start_DATETIME == end_DATETIME` (i.e. are a single point in time).
* There are a total of 306,382 unique entries (982,538 total including duplicates) in the `visit_occurrence` table that have a matching entry in the `visit_detail` table with concept code = 'Visit/IP' (so we lose 881,796 visits, but most of these are single point in time events - so we're actually only losing 25,685 non-single-point-in-time events when doing this INNER JOIN).
  * Of these, a total of 456 unique entries (456 total including duplicates) have `start_DATETIME == end_DATETIME` (i.e. are a single point in time).
* There are a total of 1,213,407 entries in `visit_occurrence` that lack a corresponding entry in `visit_detail`
  * Of these unmatched entries, 1,187,722 of them are single point events
* There are a total of 9,702,293 distinct entries in `visit_detail` (across all visit types, including outpatient)

**Mapping** There is a one-to-many relationship between `visit_occurrence` and `visit_detail`.

NOTE: There can be many `visit_detail` entries for a single `visit_occurrence`, peaking at around 80 for a single `visit_occurrence`. Thus, we need to merge together `visit_detail`s that share the same `visit_occurrence_id`

<img width="560" alt="Screen Shot 2023-01-26 at 3 10 21 AM" src="https://user-images.githubusercontent.com/5491790/214821667-65ea2e97-c4ee-4b5d-8a13-36226387ba6f.png">

On the other hand, there is only ever a maximum of one `visit_occurrence` per `visit_detail`.


**Conclusion:** It seems like simply filtering by `visit_occurrence = 'Visit/IP'` and discarding single-point-in-time events is the best way to go. We can ignore the `visit_detail` table.

The alternative matching `visit_detail` events with their corresponding `visit_occurrence` event by `visit_occurrence_id` is a complicated way for combining the accurate (start, end) time info in the `visit_detail` table with the accurate inpatient concept labeling in the `visit_occurrence` table, as this may require merging multiple `visit_detail` events together.
