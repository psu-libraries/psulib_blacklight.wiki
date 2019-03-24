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
| 007 | 007[0] == 'g' | 007[1] == 's' | Slide |
|  | 007[0] == 'h' |  | Microfilm/Microfiche |
|  | 007[0] == 'k' | 007[1] == 'h' | Photo |
|  | 007[0] == 'm' |  | Film |
|  | 007[0] == 'r' |  | Remote-sensing image |
|  | 007[0] == 's' AND the item is physically available at library/not online | 007[1] == 'd' AND 007[3] == 'b' | Vinyl disc |
|  |  | 007[1] == 'd' AND 007[3] == 'c' | 45 rpm disc |
|  |  | 007[1] == 'd' AND 007[3] == 'd' | 78 rpm disc |
|  |  | 007[1] == 'd' AND 007[3] == 'f' | CD |
|  |  | 007[1] == 'e' | Cylinder |
|  |  | 007[1] == 'w' | Wire recording |
|  |  | 007[1] == 'q' | Piano/Organ roll |
|  |  | 007[6] == 'j' | Audiocassette |
|  | 007[0] == 'v' | 007[4] == ('a' OR 'i' OR 'j') | Videocassette (Beta) |
|  |  | 007[4] == 'b' | Videocassette (VHS) |
|  |  | 007[4] == 'g' | Laser disc |
|  |  | 007[4] == 'q' | Hi-8 mm |
|  |  | 007[4] == 's' | Blu-ray |
|  |  | 007[4] == 'v' | DVD |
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