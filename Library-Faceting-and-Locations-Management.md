
**Library**: Libraries are the higher-level library, whether Arts & Humanities (located within Pattee) or Pattee generally (not including the libraries it contains, but things like Pattee 3 Stacks) or campus such as Berks. Groupings of libraries are below.

**Location**: Locations are very specific and may be a floor, a particular shelf, a collection, a drawer, or an administrative code like LOST-FIX.

**Library Group**: There are also library groups, such as all UP libraries, or libraries + Annex (see below).

**Campus**: A facet for all libraries on that campus. Other than UP, this is 1:1 Library:Campus. This will allow us to offer several different ways to approach faceting.

**UP Library**: Libraries at University Park, including the broader Pattee/Paterno and Law. This will allow people to facet to a specific library located in UP.

## Libraries and Locations Mapping

### Libraries
`949m` - library code  

* Limit search to Campus or UP Library in sidebar facets
* Search by library in Advanced Search

### Locations

`949l` - location code

* search by location in Advanced search

## Libraries and Locations Facet

For facets, we will follow the model of IU Cat in breaking things apart by Campus and by Library. e.g. https://iucat.iu.edu/?f%5Blibrary_group%5D%5B%5D=Bloomington&q=&search_field=all_field however we will not use prefixes/suffixes. The `949m` library code will power both of them.

**Campus:**
- Annex (either checkbox or field)  
  We need to be able to either search in the Annex `OR` add Annexed results to our search. Initial plan is to put it in the campus section, since both Campus and Library will use `OR` faceting vs. `AND`. Therefore, one should always be able to add "or the Annex." This will likely require more user testing as we move forward.
- UP
- Commonwealth List
- Hershey
- Dickinson

**University Park Libraries:**
- (University Park Libraries list)[https://libraries.psu.edu/about/libraries]
- Pattee Stacks
- Penn State Law

## Libraries and Locations Advanced Search

### Libraries Advanced Search

Libraries (as one group, not subdivided) and Locations will be options on the Advanced Search page.

### Locations Advanced Search

* Index locations using the label mapping currently stored in https://github.com/psu-libraries/psulib_blacklight/blob/2eec0480a497082d71cb6063049a08205fc3625b/app/javascript/psulib_blacklight/javascripts/libraries_locations.json#L1-L702 (n.b. line numbers may change). As with libraries, an record may have items in multiple locations. Possibly move to YAML?
* Add controlled drop-down under Libraries on Advanced Search and allow multi-value search, again, as with libraries.
* Order alphabetically be label in advanced search (current practice, seems like the default anyway).

When indexing locations for Advanced Search, exclude the following locations:

```
[ACAD-BLDG, ANNEXPREP, ANNEX, AVAIL_SOON, AX-CATALOG, AX-CP-LP, BINDERY-DN, BINDERY-HY, BINDERY, BINDPRP-DN, BKFLOATEMP, CATALOGING, CATO2-DN, CATO-2MAPS, CATO-2, CATOFF-HY, CATO-PARK, CHECKEDOUT, DARCHIVE-P, DEPTCHARGE, DSLOFFCHRG, FILM-CTR, FILM-PSU, HC-GCS, HIGHACRES, HOLDS, ILL-BK, ILL-BR, ILLEND, ILL-HB, ILL-HY, ILL-SL, ILL-SV, ILL, ILL-UP, ILL-WB, ILL-WS, ILL-YK, IN-MARKING, INPROCESS, INTRANSIT, LAPTOP-GWY, LAPTOP-PO, LOST-FIX, MEDIA-PRES, MISSING, ONHOLD-AA, ONHOLD-AB, ONHOLD-AC, ONHOLD-BD, ONHOLD-BK, ONHOLD-BR, ONHOLD-DE, ONHOLD-DN, ONHOLD-DP, ONHOLD-DS, ONHOLD-EG, ONHOLD-EM, ONHOLD-FE, ONHOLD-GV, ONHOLD-HB, ONHOLD-HN, ONHOLD-HY, ONHOLD-LV, ONHOLD-MA, ONHOLD-MD, ONHOLD-MK, ONHOLD-MT, ONHOLD-NK, ONHOLD-PA, ONHOLD-PM, ONHOLD-PO, ONHOLD-SL, ONHOLD-SV, ONHOLD-WB, ONHOLD-WD, ONHOLD-WS, ONHOLD-YK, ONLINE-DSL, ONLINE, ON-ORDER, ORDERED, PALCI, PSUARC-GCS, RARE-GCS, REPAIR, RESHELVING, SCANGOVDOC, SCANNING, SMITH, SOFTWAREHN, SPC-ACAD, SPC-CATOII, SPC-CATOI, SPC-SCIPRK, SPC-SCISTO, STACKS-AA, STACKS-AB, STACKS-BD, STACKS-BK, STACKS-BR, STACKS-DE, STACKS-DS, STACKS-FE, STACKS-GV, STACKS-HB2, STACKS-HB3, STACKS-HN, STACKS-LV2, STACKS-LV, STACKS-MA1, STACKS-MA2, STACKS-MA, STACKS-MK, STACKS-NK, STACKS-SL, STACKS-SV, STACKS-WB, STACKS-WS, STACKS-YK, TRANSFER, UNKNOWN]
```

This choice is intended to shorten the drop-down by removing the least useful options--non-descriptive and internal-use labels for the items. For example, it's impossible to distinguish between the different general stacks locations above. General stacks which include the library in their label (because that library does not participation in bookfloat) are not in the list above.

Note: this is a first draft of exclusions and we may consider reinclusions upon request.

## Libraries and Locations Search
Neither will be used for simple search. Faceting will allow users to narrow results.

## Libraries and Locations Display
Neither will be displayed on single item page or search results page. The data will be in the Holdings/Availability.

## Updating Locations

While Libraries will rarely change name and can be done manually, Locations are frequently added, retired, or change names -- both temporarily and permanently. A list of locations and associated labels is available here: https://cat.libraries.psu.edu/uhtbin/Lists/locations 

Fields needed from this page are: Name, Shadow, and Description. There's no reason not to include Shadow. In doing manual updates, I've turned the scraped page into a CSV formatted as:

```
Name,Holdable,Shadow,Description
ACAD-BLDG,Yes,No,"Submit request for annexed material"
ACQ-ORD,No,Yes,"Acquisitions Services - Acquisitions Order Record"
ACQREF-UP,No,No,"Acquisitions Services, 126 Paterno Library - Reference Coll."
AEROSPACE,No,No,"Rare Books & Mss, 1st Floor Paterno, Aerospace Collection"
...
```

When adding updating the current list of locations, the following tests should be run:

### Test for New Locations

Use the following steps to add new locations as key/value.

1. Test all `Name` values against location keys, e.g. `ACAD-BLDG`.
2. If a Name value is NOT in keys, test whether it is Shadow is yes or no.
3. If `Shadow == No`, then add to the file as key-value `"Name": "Description"`

Example:

1. ATRIUM-DVD is not in current location keys.
2. Test whether ATRIUM-DVD Shadow == No.
3. Because Shadow == No, add `"ATRIUM-DVD": "Pattee - 1st Floor, Franklin Atrium, Leisure Viewing Col"`

May need to test whether any breaking characters have been introduced. M-Dashes occasionally make it in and cause issues.

### Test for New Labels

1. Test each key/value in locations (it should have all non-shadow, etc., locations we plan to use because of the add new locations performed above) and Name/Description pair to see if these have changed. NOTE: Because of weird spacing issues corrected in Blacklight, it is necessary to **strip spaces** in this comparison.
2. Test whether current Blacklight map value is "Copy unavailable, request via Interlibrary Loan." Because the locations syntax is inconsistent on these and we standardized to the previous phrase, we don't want to automatically update changes.
3. If the strip-space values are not a match AND it is not an ILL syntax issue, update value to match what's in Locations.
4. Email list of updates performed for manual review?

Note: I will need to get `DSLSIADISP` updated to remove the M-Dash. Right now I just don't update it when doing manual updates.

## Libraries and Locations Translation maps

All Libraries:
```
ABINGTON: Abington
ACQ_DSL: 
ACQUISTNS:
ALTOONA: Altoona
BEAVER: Beaver
BEHREND: Behrend
BERKS: Berks
BRANDYWINE: Brandywine
DSL-CARL: Dickinson School of Law (Carlisle)
DSL-UP: Dickinson School of Law (UP)
DUBOIS: Dubois
FAYETTE: Fayette
GALLEGHENY: Greater Allegheny
GREATVLY: Great Valley
HARRISBURG: Harrisburg
HAZLETON: Hazleton
HERSHEY: College of Medicine (Hershey)
LEHIGHVLY: Lehigh Valley
MONTALTO: Mont Alto
NEWKEN: New Kensington
ONLINE: Online
SCHUYLKILL: Schuylkill
SERIAL-SRV: 
SHENANGO: Shenango
UP-ANNEX: Annex
UP-ARCHIT: Architecture & Landscape Architecture Library
UP-ARTSHUM: Arts & Humanities Library
UP-BUSINES: Business Library
UP-EDUBEHV: Social Sciences & Education Library
UP-EMS: Earth & Mineral Sciences Library
UP-ENGIN: Engineering Library
UP-GATEWAY: Global Gateways
UP-LIFESCI: Life Sciences Library
UP-MAPS: Maps and Geospatial Information
UP-MEDICAL: College of Medicine (UP)
UP-MICRO: Microforms Library
UP-OFFICE -
UP-PAMS: Physical & Mathematical Sciences Library
UP-PAT: Pattee Library and Paterno Library Stacks
UP-SOCSCI: Social Sciences & Education Library
UP-SPECCOL: Special Collections Library
WILKESBAR: Wilkes-Barre
WORLD: World Campus
WSCRANTON: Scranton
XTERNAL: 
YORK: York
ZREMOVED: 
```

Campuses:
```
ABINGTON: Abington
ALTOONA: Altoona
BEAVER: Beaver
BEHREND: Behrend
BERKS: Berks
BRANDYWINE: Brandywine
DSL-CARL: Dickinson School of Law (Carlisle)
DUBOIS: Dubois
FAYETTE: Fayette
GALLEGHENY: Greater Allegheny
GREATVLY: Great Valley
HARRISBURG: Harrisburg
HAZLETON: Hazleton
HERSHEY: College of Medicine (Hershey)
LEHIGHVLY: Lehigh Valley
MONTALTO: Mont Alto
NEWKEN: New Kensington
SCHUYLKILL: Shuylkill
SERIAL-SRV: 
SHENANGO: Shenango
???: University Park (Generate our own)
WILKESBAR: Wilkes-Barre
WORLD: World Campus
WSCRANTON: Scranton
YORK: York
```

UP libraries:
```
UP-ARCHIT: Architecture & Landscape Architecture Library
UP-ARTSHUM: Arts & Humanities Library
UP-BUSINES: Business Library
DSL-UP: Dickinson School of Law (UP)
UP-EMS: Earth & Mineral Sciences Library
UP-ENGIN: Engineering Library
UP-GATEWAY: Global Gateways
UP-LIFESCI: Life Sciences Library
UP-MAPS: Maps and Geospatial Information
UP-MEDICAL: College of Medicine (UP)
UP-MICRO: Microforms Library
UP-PAMS: Physical & Mathematical Sciences Library
UP-PAT: Pattee Library and Paterno Library Stacks
UP-SOCSCI: Social Sciences & Education Library
UP-EDUBEHV: Social Sciences & Education Library
UP-SPECCOL: Special Collections Library
```

Annex:
```
UP-ANNEX: Annex
```

Acquisitions (do we do anything with this or just use for the Access facet?):
```
ACQ_DSL
ACQUISTNS
SERIAL-SRV
```

Other, not indexing:
```
UP-OFFICE
XTERNAL
ZREMOVED 
```

## Appendix: Locations

* Locations Mapping   
  `949l` - location code
* Search by Location in Advanced Search  
* Right now, we have far more Locations than are actually practical to display. Because Locations are added frequently, we will want to use an _Exclude_ list for this vs. an include list. Exclude things like LOST-FIX, general stacks, etc. 
  Kinds of locations which people have responded to say they use:
  * Niche locations like Education Library Kits [_question_: shouldn't this be a format or some other thing?] [_answer_: this particular one may be but it's a kind of location which may not always be kit? e.g. a microscope. it's very similar to Sanborn below]
  * Locations as collections, SCL and Archives (and special collections at other campuses)
  * Leisure reading collections at locations
  * Specialized maps stuff, e.g. Sanborn collection

Ruth notes:

```
library facet

campuses(e.g.): ABINGTON, ALTOONA, BEAVER, BEHREND, UP, WILKSBARRE

university park (e.g.): UP-ARCHIT, UP-ARTSHUM, UP-BUSINES, DSL-UP

advanced search library: everybody

Mapping logic:

IF 949m in list campuses:
  apply translation map & add library facet
IF 949m in list UP libraries:
  apply translation map AND add "University Park" both to library facet

e.g.
BRANDYWINE => library="Brandywine"
UP-SPECCOL => library=["Special Collections Library", "University Park"]

make unique, since anything with multiple volumes may well have a lot at the same location.

Display logic:

Facet Availability:
just use availability indexed data

Facet campuses
ONLY display if Library in list of campuses and/or University Park

Facet University Park Libraries
ONLY display if library in list of UP libraries

In Advanced Search
include all campuses + UP Libraries, INCLUDING University Park
```