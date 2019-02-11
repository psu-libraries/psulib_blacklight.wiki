Serials titles are indexed as part of their records. The 780 and 785 fields are used to link previous versions of the serial and successive versions of the serial. These may be exact matches, titles which are split, titles which are merged, etc. For example, some large journals get split into several titles, Phys Rev A, B, C, etc. Some journals are taken over by another group. Some journals change title because they're being run by students and those students get overly-excited about terms like "Forum" vs. "Review."

## Preceding and Succeeding Entries and Series Titles

| MARC fields | description |
| --- | --- |
| 245ab | [see Title fields](https://github.com/psu-libraries/psulib_blacklight/wiki/Title-Fields-Indexing-and-Display) |
| 780 | preceding entry - different indicators specify whether the current title fully, partly, etc., continues the previous serial, in this entry |
| 785 | succeeding entry - different indicators specify whether the listed title fully, partly, etc., continues this current serial |

| MARC Fields | Label |
| --- | --- |
| 780\|00\|iabdghkmnopqrstuxyz3:780\|02\|iabdghkmnopqrstuxyz3 | Continues |
| 780\|01\|iabdghkmnopqrstuxyz3:780\|03\|iabdghkmnopqrstuxyz3 | Continues in Part |
| 780\|04\|iabdghkmnopqrstuxyz3 | Formed From |
| 780\|05\|iabdghkmnopqrstuxyz3 | Absorbed |
| 780\|06\|iabdghkmnopqrstuxyz3 | Absorbed in Part |
| 780\|07\|iabdghkmnopqrstuxyz3 | Separated From |
| 785\|00\|iabdghkmnopqrstuxyz3:785\|02\|iabdghkmnopqrstuxyz3 | Continued By |
| 785\|01\|iabdghkmnopqrstuxyz3:785\|03\|iabdghkmnopqrstuxyz3 | Continued in Part By |
| 785\|04\|iabdghkmnopqrstuxyz3 | Absorbed By |
| 785\|05\|iabdghkmnopqrstuxyz3 | Absorbed in Part BY |
| 785\|06\|iabdghkmnopqrstuxyz3 | Split Into |
| 785\|07\|iabdghkmnopqrstuxyz3 | Merged to Form |
| 785\|08\|iabdghkmnopqrstuxyz3 | Changed Back To |


## Display Behaviors

On each record, the titles in these fields will be linked to search for that title, specifically the `title_245ab_tsim`. The previous and succeeding issues are the 245 title not the 440/490 title (which is of a series vs. a serial).

## Possible indexing

```
# Preceding Entry

to_field "continues_display", extract_marc("780|00|iabdghkmnopqrstuxyz3:780|02|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "continues_in_part_display", extract_marc("780|01|iabdghkmnopqrstuxyz3:780|03|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "formed_from_display", extract_marc("780|04|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "absorbed_display", extract_marc("780|05|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "absorbed_in_part_display", extract_marc("780|06|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "separated_from_display", extract_marc("780|07|iabdghkmnopqrstuxyz3", trim_punctuation: true)

# Succeeding Entry fields
to_field "continued_by_display", extract_marc("785|00|iabdghkmnopqrstuxyz3:785|02|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "continued_in_part_by_display", extract_marc("785|01|iabdghkmnopqrstuxyz3:785|03|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "absorbed_by_display", extract_marc("785|04|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "absorbed_in_part_by_display", extract_marc("785|05|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "split_into_display", extract_marc("785|06|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "merged_to_form_display", extract_marc("785|07|iabdghkmnopqrstuxyz3", trim_punctuation: true)
to_field "changed_back_to_display", extract_marc("785|08|iabdghkmnopqrstuxyz3", trim_punctuation: true)
```