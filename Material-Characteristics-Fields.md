The `300` fields describe the physical characteristics, intellectual characteristics (e.g. musical key), digital characteristics, publication frequency, etc., of the materials being described. **We will use these for display**. There are certain things which might be good for facets, e.g. Form of Work or Musical Key. **But we don't have enough data in these fields to facet**.

* Display only (not indexing/boosting)
* Not a facet

## Material Characteristics' Fields

| MARC fields | description | label |
| --- | --- | --- |
| `300abcefg3:340abcdefhijkmno` | Physical description and medium | Physical Description |
| `380a` | Form of the work, e.g. Play | Form of work |
| `310ab:321ab` | Current publication frequency & former publication frequency | Publication Frequency |
| `385ma` | characteristics of the audience | Audience |
| `306a` | Duration (this field will be one or more NNNNNN and should be interpreted to HH:MM:SS or even a textual way of reading it) | Duration |
| `344abcdefgh` | sound characteristics (all kinds of info about the sound quality) | Sound Characteristics |
| `383abcde` | Numeric designation of musical work, opus numbers, etc. | Musical Work Number |
| `348a` | Format of the notated music | Music Format |
| `384a` | Musical key |  |
| `382abdenprst` | Medium of performance |  |
| `346ab3` | Video file characteristics |  |
| `347abcdef3` | Digital file characteristics |  |

## Display

These will be displayed but not linked to anything else. Field 306, duration, will need to be parsed to display as something other than NNNNNN. For example, HH:MM:SS (or NN:NN:NN). 
