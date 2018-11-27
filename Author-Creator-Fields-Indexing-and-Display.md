## Display

```
to_field 'author_person_display', extract_marc('100aqbcdkj', trim_punctuation: true, alternate_script: false)
to_field 'author_corp_display', extract_marc('110abcdfgklnj', trim_punctuation: true, alternate_script: false)
to_field 'author_meeting_display', extract_marc('111abcdfgklnpqj', trim_punctuation: true, alternate_script: false)
to_field 'addl_author_display', extract_marc('700aqbcdjk:710abcdfgjkln:711abcdfgjklnpq', trim_punctuation: true, alternate_script: false)
```

## Vernacular field copies
```
to_field 'author_person_vern_display', extract_marc('100aqbcdkj', trim_punctuation: true, :alternate_script=>:only)
to_field 'author_corp_vern_display', extract_marc('110abcdfgklnj', trim_punctuation: true, :alternate_script=>:only)
to_field 'author_meeting_vern_display', extract_marc('111abcdfgklnpqj', trim_punctuation: true, :alternate_script=>:only)
to_field 'addl_author_vern_display', extract_marc('700aqbcdkj:710abcdfgklnj:711abcdfgklnpqj', trim_punctuation: true, :alternate_script=>:only)
```

## Are there things we can do with relators?
```
to_field 'relator', extract_marc('100e:110e:111e')
```