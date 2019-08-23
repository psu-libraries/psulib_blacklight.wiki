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
| 852hi | the two parts of the call number. Join subfields (space-separated). | call number (possibly brief note on call number, but it's all basically text) | Call no. | should exist on every record with this data |
| 866az | data about core materials. Join subfields (space-separated). | free text | ? | will exist on most records |
| 867az | data about supplements. Join subfields (space-separated). | free text | ? | will only exist if supplements being described |
| 868az | data about indexes. Join subfields (space-separated). | free text | ? | will only exist if indexes being described |

## Index and Grouping

Each section should be grouped with one 852 and the following 866/867/868 fields. Encountering another 852 field should restart the grouping. Encountering something other than 86* should stop the process. So we might get the following groupings:

```
852
866
852
868
852
866
852
866
867
868
```

Gathering example records:

- 852s (in all of the below)
- simple 866s in: 20270157, 20025307, 2155687, 2042113
- 867s: 1681275, 1979901, 1994409, 2004296, 2065914, 15417033, 15417373, 2701356 (boundwith), 2701384 (boundwith), 3276182 (boundwith)
- 868s in: 1199576, 127466, 821732, 1199576
- 868, 867, *and* 868 in: 189479 (also very long fields)

Note: Stanford puts these all in one big field with " -|- " separating each value. Blank if no value (e.g. `library code -|- location code -|-  -|- public note -|- dates`.

## Display

Use library and location codes to pair the indexed fields with the holdings/availability display. Things we will need to check for:

- do we have records where we get more than one grouping for a holdings entry or should we just expect at most one of these 852 sets per holdings/availability?
- how do we set up field display in a way that isn't too expansive?
- some data is wrong (e.g. 1220805 - see classic cat). How can we check this for updating/improvement?