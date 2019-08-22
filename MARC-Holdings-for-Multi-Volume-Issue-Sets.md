## Overview of MARC Holdings

When a publication is some kind of continuation (journals, periodicals, newspapers, etc.), it may include MARC holdings for each location. This provides information about the copies we have, where they are, and any additional notes to help people find/use them. For example, if a publication ran from 1983-2013, we might only have 1985/1986-2001/2002 because we started getting an electronic subscription. It might have a note that the current year is in the Arts & Humanities library and the rest are in the Annex.

These fields have two foreseeable challenges:

1. They repeat in groups without any subfield tying those groups together. Therefore, our script must group them.
2. The ideal display is within the holdings/availability area. See https://searchworks.stanford.edu/view/6772831 for an example of display.

Each section _should_ start with an 852.

## MARC Fields

| MARC field | description | expected value | label | usage |
| --- | --- | --- | --- | --- |
| 852b | library code | uses library code | none | should exist on every record with this data |
| 852c | location code | uses location codes | none | should exist on every record with this data |
| 852hi | the two parts of the call number. Join subfields (space-separated). | call number | Call no. | should exist on every record with this data |
| 866az | data about core materials. Join subfields (space-separated). | free text | ? | will exist on most records |
| 867az | data about supplements. Join subfields (space-separated). | free text | ? | will only exist if supplements being described |
| 868az | data about indexes. Join subfields (space-separated). | free text | ? | will only exist if indexes being described |

## Index and Grouping



Note: Stanford puts these all in one big field with " -|- " separating each value. Blank if no value (e.g. `library code -|- location code -|-  -|- public note -|- dates`.

## Display

Use library and location codes to pair the indexed fields with the