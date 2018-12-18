The `300` fields describe the physical characteristics, intellectual characteristics (e.g. musical key), digital characteristics, publication frequency, etc., of the materials being described. **We will use these for display**. There are certain things which might be good for facets, e.g. Form of Work or Musical Key. **But we don't have enough data in these fields to facet**.

* Display only (not indexing/boosting)
* Not a facet

## Material Characteristics' Fields

| MARC fields | description |
| --- | --- |
| 300/340 | Physical description and medium |
| 380 | Form of the work, e.g. Play |
| 310/321 | Current publication frequency & former publication frequency |
| 385 | characteristics of the audience |
| 306 | Duration (this field will be one or more NNNNNN and should be interpreted to HH:MM:SS or even a textual way of reading it) |
| 344 | sound characteristics (all kinds of info about the sound quality) |
| 383 | Numeric designation of musical work, opus numbers, etc. |
| 348 | Format of the notated music |
| 384 | Musical key |
| 382 | Medium of performance |
| 346 | Video file characteristics |
| 347 | Digital file characteristics |

## Display

These will be displayed but not linked to anything else. Field 306, duration, will need to be parsed to display as something other than NNNNNN. For example, HH:MM:SS (or NN:NN:NN). 

## Material Characteristics Traject Mapping

```
## work physical characteristics

# 300 / 340 (physical description / physical medium)
to_field "phys_desc_display", extract_marc("300abcefg3:340abcdefhijkmno")

# 380 form of work
to_field "form_work_display", extract_marc("380a")

## work other characteristics

# 310 / 321 (current publication frequency / former publication frequency)
# this version has the dates combined, vs. current and ongoing. However, as former things should have dates attached and will be secondary, it should work for display.
to_field "frequency_display", extract_marc("310ab:321ab") 

# 385
to_field "audience_display", extract_marc("385ma")

## a/v and print music works

# 306 duration
# this field will be one or more NNNNNN and should be interpreted to HH:MM:SS or even a textual way of reading it
to_field "duration_display", extract_marc("306a")

# 344 sound characteristics
to_field "sound_display", extract_marc("344abcdefgh")

# 383 numeric designation of musical work
to_field "music_numerical_display", extract_marc("383abcde")

# 348 format of notated music
to_field "music_format_display", extract_marc("348a")

# 384  musical key
to_field "music_key_display", extract_marc("384a")

# 382 medium of performance
# this will need to be parsed to be useful, it may need more delicate indexing. It may just require display parsing.
to_field "performance_display", extract_marc("382abdenprst")

# 346 video characteristics
to_field "video_file_display", extract_marc("346ab3")

## digital files

# 347 digital file characteristics
to_field "digital_file_display", extract_marc("347abcdef3")
```