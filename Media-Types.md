While the [Formats](Formats) field indicates the _kind_ of material, e.g. a Book, a Musical sound recording, a video, we need to be able to distinguish between formats and the physical media on which they're transmitted. For example, one may need to limit results by DVDs or Blu-Rays. The music department is encouraging students to listen to jazz on vinyl discs.

This field will only be used for faceting and advanced search.

## Media Types Mapping
| MARC Field | Main Test | Sub-Test | Display Label |
| --- | --- | --- | ---|
| 949a | contains `BLU-RAY` <br> (case-insensitive) |  | Blu-ray |
|  | contains `ZVC` OR `ARTVC` OR `MVC` <br> (case-insensitive) |  | Videocassette (VHS) |
|  | contains `ZDVD` OR `ARTDVD` OR `MDVD` OR `ADVD` OR `DVD` <br> (case-insensitive) |  | DVD |
|  | contains `AVC` <br> (case-insensitive) |  | Videocassette |
|  | contains `ZVD` OR `MVD` <br> (case-insensitive) |  | Laser disc |
| 007 | 007[0] = 'g' | 007[1] = 's' | Slide |
|  | ~~007[0] = 'h'~~ |  | ~~Microfilm/Microfiche~~ |
|  | 007[0] = 'k' | 007[1] = 'h' | Photo |
|  | 007[0] = 'm' |  | Film |
|  | 007[0] = 'r' |  | Remote-sensing image |
|  | 007[0] = 's' AND the item is physically available at library/not online | 007[1] = 'd' AND 007[3] = 'b' | Vinyl disc |
|  |  | 007[1] = 'd' AND 007[3] = 'c' | 45 rpm disc |
|  |  | 007[1] = 'd' AND 007[3] == 'd' | 78 rpm disc |
|  |  | 007[1] = 'd' AND 007[3] == 'f' | CD |
|  |  | 007[1] = 'e' | Cylinder |
|  |  | 007[1] = 'w' | Wire recording |
|  |  | 007[1] = 'q' | Piano/Organ roll |
|  |  | 007[6] = 'j' | Audiocassette |
|  | 007[0] = 'v' | 007[4] = ('a' OR 'i' OR 'j') | Videocassette (Beta) |
|  |  | 007[4] = 'b' | Videocassette (VHS) |
|  |  | 007[4] = 'g' | Laser disc |
|  |  | 007[4] = 'q' | Hi-8 mm |
|  |  | 007[4] = 's' | Blu-ray |
|  |  | 007[4] == 'v' | DVD |
|  |  | else | Other video |
| 538a <br> (alternate_script false) | contains `Bluray` OR `Blu-ray` OR `Blu ray` (case-insensitive) |  | Blu-ray |
| | contains  `VHS` <br> (case-insensitive) |  | Videocassette (VHS) |
| | contains  `DVD` <br> (case-insensitive) |  | DVD |
| | ~~contains  `CAV` OR `CLV` <br> (case-insensitive)~~ |  | ~~Laser disc~~ (Fall 2023, Caving issue)
| | contains  `VCD` OR `Video CD` OR `VideoCD` <br> (case-insensitive) |  | Video CD |
| 300b AND 347b <br> (alternate script false) | contains MP4 <br> (case-insensitive) |  | MPEG-4 |
|  | contains  `VCD` OR `Video CD` OR `VideoCD` <br> (case-insensitive) |  | Video CD |
| 300a AND 338a <br> (alternate_script false) | contains `audio roll` OR `piano roll` OR `organ roll` <br> (case-insensitive) |  | Piano/Organ roll |
| 300{ATOZ} <br> (alternate_script false) | matches `%r{(sound\|audio) discs? (\((ca. )?\d+.*\))?\D+((digital\|CD audio)\D*[,\;.])? (c )?(4 3/4\|12 c)}` | does not contain `/(DVD\|SACD\|blu[- ]?ray)/` | CD |
|  | matches `%r{33(\.3\| 1/3) ?rpm}` | matches `/(10\|12) ?in/` | Vinyl disc |
| 300a <br> (alternate_script false) | ~~contains `microfilm` OR `microfiche` (case-insensitive)~~ |  | ~~Microfilm/Microfiche~~ |
|  | contains `photograph` <br> (case-insensitive) |  | Photo |
|  | contains `remote-sensing image` OR `remote sensing image` <br> (case-insensitive) |  | Remote-sensing image |
|  | contains `slide` <br> (case-insensitive) |  | Slide |

Updated 2021-04-27 to remove Microfilm/Microfiche as that's being moved to formats as part of addressing indexing bug.

##  Media Types Display
Media Types are not displayed on single item view and search results view.

##  Media Types Facet
Media Types facet is displayed in the [sidebar faceting](Blacklight-Catalog-Fields#facets) of search results. 

##  Media Types Advanced Search
Media Types dropdown is included in Advanced Search.
