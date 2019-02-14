While the [Formats](https://github.com/psu-libraries/psulib_blacklight/wiki/Formats-and-Resources-Fields) field indicates the _kind_ of material, e.g. a Book, a Musical sound recording, a video, we need to be able to distinguish between formats and the physical media on which they're transmitted. For example, one may need to limit results by DVDs or Blu-Rays. The music department is encouraging students to listen to jazz on vinyl discs.

This field will only be used for faceting and advanced search.

## Indexing

The following table has field-by-field logical tests which should be used to determine media type. Because of the nested nature of some fields (e.g. when 007 value[0] is 's' and it's in the library and value[1] is d and value [3] is b, then it's a vinyl disc), these are split into two columns.

| field | main test| sub-test | label |
| --- | --- | --- | ---|
| 949a | contains `BLU-RAY` (case-insensitive) |  | Blu-ray |
|  | contains `ZVC` OR `ARTVC` OR `MVC` (case-insensitive) |  | Videocassette (VHS) |
|  | contains `ZDVD` OR `ARTDVD` OR `MDVD` OR `ADVD` OR `DVD` (case-insensitive) |  | DVD |
|  | contains `AVC` (case-insensitive) |  | Videocassette |
|  | contains `ZVD` OR `MVD` (case-insensitive) |  | Laser disc |
| 007 | when value[0] == 'g' | if value[1] == 's' | Slide |
|  | when value[0] == 'h' |  | Microfilm/Microfiche |
|  | when value[0] == 'k' | if value[1] == 'h' | Photo |
|  | when value[0] == 'm' |  | Film |
|  | when value[0] == 'r' |  | Remote-sensing image |
|  | when value[0] == 's' AND the item is physically available at library/not online | if value[1] == 'd' AND value[3] == 'b' | Vinyl disc |
|  |  | if value[1] == 'd' AND value[3] == 'c' | 45 rpm disc |
|  |  | if value[1] == 'd' AND value[3] == 'd' | 78 rpm disc |
|  |  | if value[1] == 'd' AND value[3] == 'f' | CD |
|  |  | if value[1] == 'e' | Cylinder |
|  |  | if value[1] == 'w' | Wire recording |
|  |  | if value[1] == 'q' | Piano/Organ roll |
|  |  | if value[6] == 'j' | Audiocassette |
|  | when value[0] == 'v' | if value[4] =='a' OR 'i' OR 'j' | Videocassette (Beta) |
|  |  | if value[4] == 'b' | Videocassette (VHS) |
|  |  | if value[4] == 'g' | Laser disc |
|  |  | if value[4] == 'q' | Hi-8 mm |
|  |  | if value[4] == 's' | Blu-ray |
|  |  | if value[4] == 'v' | DVD |
|  |  | else | Other video |
| 538a (alternate_script: false) | if contains `Bluray` OR `Blu-ray` OR `Blu ray` |  | Blu-ray |
| | if contains  `VHS` |  | Videocassette (VHS) |
| | if contains  `DVD` |  | DVD |
| | if contains  `CAV` OR `CLV` |  | Laser disc
| | if contains  `VCD` OR `Video CD` OR `VideoCD` |  | Video CD |
| 300b AND 347b (alternate script false) | if contains MP4 |  | MPEG-4 |
|  | if contains  `VCD` OR `Video CD` OR `VideoCD` |  | Video CD |
| 300a AND 338a | contains `audio roll` OR `piano roll` OR `organ roll` |  | Piano/Organ roll |
| 300{ATOZ} | `if value =~ %r{(sound\|audio) discs? (\((ca. )?\d+.*\))?\D+((digital\|CD audio)\D*[,\;.])? (c )?(4 3/4\|12 c)}` | `unless value =~ /(DVD\|SACD\|blu[- ]?ray)/` | CD |
|  | `if value =~ %r{33(\.3\| 1/3) ?rpm}` | `if value =~ /(10\|12) ?in/` | Vinyl disc |
| 300a | contains `microfilm` OR `microfiche` (case-insensitive) |  | Microfilm/Microfiche |
|  | contains `photograph` (case-insensitive) |  | Photo |
|  | contains `remote-sensing image` OR `remote sensing image` (case-insensitive) |  | Remote-sensing image |
|  | contains `slide` (case-insensitive) |  | Slide |

## Facet

This should be displayed in the [Media Type location in facets](https://github.com/psu-libraries/psulib_blacklight/wiki/Blacklight-Catalog-Fields#facets)

## Advanced Search

Include in Advanced Search.

## Temporary Documentation

This gist, based on Stanford but adapted in consultation with our AV cataloger and head of the music/media library https://gist.github.com/ruthtillman/4435d1755fabc6c362d0c30d71f79987 would be our starting point but can be deleted from the wiki once it's been added to the code/adapted/streamlined as needed. Of note, the field will need to be made unique once it's done being built.