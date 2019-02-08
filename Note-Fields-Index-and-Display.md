MARC records may contain several notes from a wide variety of optional note fields. For example, books in special collections are more likely to be "Bound With" than books elsewhere (see [Bound With details](https://github.com/psu-libraries/psulib_blacklight/wiki/Bound-With-in-Linked-Notes)). Archival materials are most likely to have "Biographical Note." Penn State's (and others') dissertations should have the "Dissertation Note," etc.

These notes are primarily intended for display purposes, to convey more information about the item or record to the end user.

Common/important notes are: 505 (Table of Contents) and 520 (Abstract). We will want to prioritize these notes and index the 505 in keyword search.

## Note Fields

In this table, the description comes from the label for that particular form. [Ruth's note: lmk if you want me to spell out any of these further.]

| MARC field | description|
| --- | ---|
| 5003a:5903a | Note |
| 501a | "With" |
| 502abcdgo | Dissertation Note |
| 504ab | Bibliography Note |
| 505(???) | Table of Contents |
| 506abcdefu | Restrictions on Access |
| 507ab | scale note for graphic material |
| 508a | Creation/Production Credits Note |
| 510\| \*\|3abcux | Citation/References Note |
| 510\|0\*\|3abcux:510\|1\*\|3abcux | Indexed By |
| 510\|2\*\|3abcux | Selectively indexed By |
| 510\|3\*\|3abcux:510\|4\*\|3abcux | References |
| 511a | Participant/Performer Note |
| 513ab | Type of Report and Period Covered Note |
| 515a | Special Numbering |
| 516a | Type of File/Data |
| 518adop3 | Data/Place of Event |
| 520 | Summary |
| 521\| \*\|3ab:521\|8\*\|3ab:521\|3\*\|3ab:521\|4\*\|3ab | Audience |
| 521\|0\*\|3ab | Reading Grade |
| 521\|1\*\|3ab | Interest Age |
| 521\|2\*\|3ab | Interest Grade |
| 522a | Geographic Coverage |
| 5243a | Preferred Citation |
| 525a | Supplement Note |
| 530abc3 | Other Forms |
| 533abcdefmn3 | Reproduction Note |
| 534pabcefklmnotxz3 | Original Version |
| 535\|1\*\|3abcdg | Location of Originals |
| 535\|2\*\|3abcdg | Location of Duplicates |
| 536abcdefgh | Funding Information |
| 538aiu3 | Technical Details |
| 540abcdu3 | Terms of Use and Reproduction |
| 541\| \*\|abcdefhn3:541\|1\*\|abcdefhn3 | Source of Acquisition |
| 542\| \*\|abcdefghijklmnopqrsu3:542\|1\*\|abcdefghijklmnopqrsu3 | Copyright Note |
| 544\|0\*\|abcden3 | Associated Materials |
| 544\|1\*\|abcden3:544\| \*\|abcden3 | Related Materials |
| 545\| \*\|abu:545\|1\*\|abu | Administrative Note |
| 545\|0\*\|abu | Biographical Note |
| 546ab3 | Language Note |
| 547a | Title Varies |
| 550a | Issuing Body |
| 555\| \*\|abcd3:555\|8\*\|abcd3e | Index Note |
| 555\|0\*\|abcd3 | Finding Aid Note |
| 556az | Documentation Information |
| 561\| \*\|au3:561\|1\*\|au3 | Provenance |
| 562abcde3 | Version/Copy ID |
| 567ab | Methodology Note |
| 580a | Complexity Note |
| 583\| \*\|abcdefhijklnouz3:583\|1\*|abcdefhijklnouz3 | Action Note |
| 585a3 | Exhibitions |
| 586a3 | Awards |
| 591a ([handled separately](https://github.com/psu-libraries/psulib_blacklight/wiki/Bound-With-in-Linked-Notes)!) | Bound With |

## Note Fields Search

Currently, include 505 to keyword search.

## Note Fields Display

Most of these notes will be displayed near the bottom of the record. While there are a _lot_ of possible notes, few records will have more than 3-5 notes. Most will have fewer.

## Sample Indexing Code Field-by-Field

```
# Note fields:
#
# 500 - Note
to_field "general_note_display", extract_marc("5003a:5903a")

# 501 - "With"
to_field "with_note_display", extract_marc("501a")

# 502 - Dissertation Note
to_field "dissertation_note_display", extract_marc("502abcdgo")

# 504 - Bibliography Note
to_field "bibliography_note_display", extract_marc("504ab")

# 505 - Table of Contents

# 506 - Restrictions on Access
to_field "restrictions_access_note_display", extract_marc("506abcdefu")

# 507 - scale note for graphic material
to_field "scale_graphic_material_note_display", extract_marc("507ab")

# 508 - Creation/Production Credits Note
to_field "creation_production_credits_display", extract_marc("508a")

# 510 - Citation/References Note
to_field "citation_references_note_display", extract_marc("510| *|3abcux")
to_field "indexed_by_note_display", extract_marc("510|0*|3abcux:510|1*|3abcux")
to_field "selectively_indexed_by_note_display", extract_marc("510|2*|3abcux")
to_field "references_note_display", extract_marc("510|3*|3abcux:510|4*|3abcux")

# 511 - Participant/Performer Note
to_field "participant_performer_display", extract_marc("511a")

# 513 - Type of Report and Period Covered Note
to_field "type_report_period_note_display", extract_marc("513ab")

# 515 - Special Numbering
to_field "special_numbering_display", extract_marc("515a")

# 516 - Type of File/Data
to_field "file_data_type_display", extract_marc("516a")

# 518 - Data/Place of Event
to_field "date_place_event_note_display", extract_marc("518adop3")

# 520 - Abstract

# 521 - Audience
to_field "audience_display", extract_marc("521| *|3ab:521|8*|3ab:521|3*|3ab:521|4*|3ab")
to_field "reading_grade_display", extract_marc("521|0*|3ab")
to_field "interest_age_display", extract_marc("521|1*|3ab")
to_field "interest_grade_display", extract_marc("521|2*|3ab")

# 522 - Geographic Coverage
to_field "geographic_coverage_display", extract_marc("522a")

# 524 - Preferred Citation
to_field "preferred_citation_display", extract_marc("5243a")

# 525 - Supplement Note
to_field "supplement_display", extract_marc("525a")

# 530 - Other Forms
to_field "other_forms_display", extract_marc("530abc3")

# 533 - Reproduction Note
to_field "reproduction_note_display", extract_marc("533abcdefmn3")

# 534 - Original Version
to_field "original_version_note_display", extract_marc("534pabcefklmnotxz3")

# 535 - location of original or duplicates (indicators indicate which)
to_field "originals_loc_display", extract_marc("535|1*|3abcdg")
to_field "dup_loc_display", extract_marc("535|2*|3abcdg")

# 536 - Funding Information
to_field "funding_information_display", extract_marc("536abcdefgh")

# 538 - Technical Details
to_field "technical_details_display", extract_marc("538aiu3")

# 540 - Terms of Use and Reproduction
to_field "terms_use_reproduction_display", extract_marc("540abcdu3")

# 541 - Source of Acquisition
to_field "source_aquisition_display", extract_marc("541| *|abcdefhn3:541|1*|abcdefhn3")

# 542 - Copyright Note
to_field "copyright_status_display", extract_marc("542| *|abcdefghijklmnopqrsu3:542|1*|abcdefghijklmnopqrsu3")

# 544 - Associated Materials
to_field "associated_materials_display", extract_marc("544|0*|abcden3")
to_field "related_materials_display", extract_marc("544|1*|abcden3:544| *|abcden3")

# 545 - Biographical/Historical Note
to_field "administrative_history_note_display", extract_marc("545| *|abu:545|1*|abu")
to_field "biographical_sketch_note_display", extract_marc("545|0*|abu")

# 546 - Language Note
to_field "language_note_display", extract_marc("546ab3")

# 547 - Title Varies
to_field "former_title_display", extract_marc("547a")

# 550 - Issuing Body
to_field "issuing_display", extract_marc("550a")

# 555 - index/finding aid note (indicators vary)
to_field "index_note_display", extract_marc("555| *|abcd3:555|8*|abcd3e")
to_field "finding_aid_note_display", extract_marc("555|0*|abcd3")

# 556 - Documentation Information
to_field "documentation_info_note_display", extract_marc("556az")

# 561 - Provenance
to_field "provenance_note_display", extract_marc("561| *|au3:561|1*|au3")

# 562 - Version/Copy ID
to_field "version_copy_id_note_display", extract_marc("562abcde3")

# 567 - Methodology Note
to_field "methodology_display", extract_marc("567ab")

# 580 - Complexity Note
to_field "complexity_display", extract_marc("580a")

# 583 - Action Note
to_field "action_note_display", extract_marc("583| *|abcdefhijklnouz3:583|1*|abcdefhijklnouz3")

# 585 - Exhibitions
to_field "exhibitions_display", extract_marc("585a3")

# 586 - Awards
to_field "awards_display", extract_marc("586a3")

# 591 - Bound With
to_field "bound_with_display", extract_marc("591a")

#
# For the following notes, the only field to index is "a": 500, 501, 508, 511, 515, 516, 522, 524, 525, 547, 550, 567, 580
#
```