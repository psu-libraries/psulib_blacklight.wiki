```
# Note fields:
#
# 500a - Note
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
```