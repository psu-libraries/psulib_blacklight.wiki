The `300` fields describe the physical characteristics, intellectual characteristics (e.g. musical key), digital characteristics, publication frequency, etc., of the materials being described. **We will use these for display**. There are certain things which might be good for facets, e.g. Form of Work or Musical Key. **But we don't have enough data in these fields to facet**.

* Display only (not indexing/boosting)
* Not a facet

## Material Characteristics' Fields

| MARC fields | description | label | Multivalued? |
| --- | --- | --- | --- |
| `300abcefg3:340abcdefhijkmno3` | Physical description and medium | Physical Description | Yes |
| `306a` | Duration (this field will be one or more NNNNNN and should be interpreted to HH:MM:SS or even a textual way of reading it) | Duration | Yes |
| `310ab:321ab` | Current publication frequency & former publication frequency | Publication Frequency | Yes |
| `344abcdefgh3` | sound characteristics (all kinds of info about the sound quality) | Sound Characteristics | Yes |
| `346ab3` |  | Video File Characteristics | Yes |
| `347abcdef3` |  | Digital File Characteristics | Yes |
| `348a3` | Format of the notated music | Format of Notated Music | Yes |
| `362a` |  | Dates of Publication and/or Sequential Designation | Yes |
| `380a` | Form of the work, e.g. Play | Form of work | Yes |
| `384a3` |  | Musical Key | Yes |
| `382abdenprst3` |  | Medium of Performance | Yes |
| `383abcde` | Numeric designation of musical work, opus numbers, etc. Will need separators `;` between each instance of `abcd` subfields, `e` subfield does not require separator before it. | Musical Work Number | Yes |
| `385ma` | characteristics of the audience  (m: a)| Audience | Yes |

## Display

These will be displayed but not linked to anything else. Field 306, duration, will need to be parsed to display as something other than NNNNNN. For example, HH:MM:SS (or NN:NN:NN). 
