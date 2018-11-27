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
```