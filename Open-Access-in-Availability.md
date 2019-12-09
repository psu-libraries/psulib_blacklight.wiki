The Library downloads sets of Open Access records to enhance its collection. We want to be able to filter Open Access only records in the collection. These may be used by non-PSU people using our catalog, by professors who want to develop OA-centric reading lists and syllabi in order to promote reuse, etc. This also aligns with our strategic goal to promote open access.

Rather than add another sidebar filter for now, it makes sense to consider Open Access as another form of Availability. We may test and change this later on. We will update Availability to add the field "Open Access" to "In the Library" "Online" "On Order."

Currently, we have a set of protocols for distinguishing between Open Access and things like government documents, which may be open by their nature. This indexing process will identify records which are the former.

## MARC Fields

We can identify these records using the values of two different MARC subfields.

| MARC Field  | description | expected value |
| --- | --- | --- |
| 506 subfield 2 | Field 506 records conditions on access. subfield 2 indicates source. We are tagging all these records with "star" in subfield 2. However, some others are tagged with it, so this value is not enough in itself | `star` |
| 856 subfield 7 | this subfield records the access status of a link (856). It uses 0, 1, u, z to record whether an item is open access. OA items are `0`. | `0` |