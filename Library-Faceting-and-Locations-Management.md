## Definitions

**Library**: Libraries are the higher-level library, whether Arts & Humanities (located within Pattee) or Pattee generally (not including the libraries it contains, but things like Pattee 3 Stacks) or campus such as Berks. Groupings of libraries are below.

**Location**: Locations are very specific and may be a floor, a particular shelf, a collection, a drawer, or an administrative code like LOST-FIX.

**Library Group**: There are also library groups, such as all UP libraries, or libraries + Annex (see below).

## How to handle these in Blacklight

We will follow the model of IU Cat in breaking things apart by Campus and by Library. e.g. https://iucat.iu.edu/?f%5Blibrary_group%5D%5B%5D=Bloomington&q=&search_field=all_field however we will not use prefixes/suffixes. The 949m library code will power both of them. Campuses will consist of University Park, all commonwealth campuses, Hershey, and Dickinson. Libraries will be all university park libraries, Penn State Law, and the general Pattee stacks (AFAIK Paterno has no general stacks and thus will not appear).

Annex: We need to be able to either search in the Annex OR add Annexed results to our search. Initial plan is to put it in the campus section, since both Campus and Library will use OR faceting vs. AND. Therefore, one should always be able to add "or the Annex." This will likely require more user testing as we move forward.

See the **Library Groups** section at the bottom for codes.

**Campus:**
- [Annex? either checkbox or field]
- UP
- Commonwealth List
- Hershey
- Dickinson

**University Park Libraries:**

- (use list here University Park Libraries) https://libraries.psu.edu/about/libraries update stuff like microforms and - whatnot
- Pattee Stacks
- Penn State Law

### Indexing Libraries

`949m` - library code  

* Limit search to Campus or Library in sidebar facets
* Search by Campus or Library in Advanced Search

Note: in the current catalog, faceting to library includes Annex materials. Ruth should talk to librarians and access services about usage and figure out how we want to integrate it. As product owner, Ruth is 100% against including without some kind of indicator/way to turn it off, but this could be an autochecked "Annex" box which users can uncheck to turn off.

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
SCHUYLKILL: Shuylkill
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

### Locations

* Search by Location in Advanced Search

`949l` - location code  

Right now, we have far more Locations than are actually practical to display. Because Locations are added frequently, we will want to use an _Exclude_ list for this vs. an include list. Exclude things like LOST-FIX, general stacks, etc. 

Kinds of locations which people have responded to say they use:

* Niche locations like Education Library Kits [_question_: shouldn't this be a format or some other thing?] [_answer_: this particular one may be but it's a kind of location which may not always be kit? e.g. a microscope. it's very similar to Sanborn below]
* Locations as collections, SCL and Archives (and special collections at other campuses)
* Leisure reading collections at locations
* Specialized maps stuff, e.g. Sanborn collection

### Library Groups

These exist in The Cat but we may not do much with them here. We may want to build our own following groups:

Campus facet:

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

UP library facet:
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

Availability
```
ONLINE: Online
all other libraries: In the Library
acquisitions list: On Order
```

Annex:
```
UP-ANNEX: Annex
```

Acquisitions:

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

Ruth notes:
```
library facet

campuses(e.g.): ABINGTON, ALTOONA, BEAVER, BEHREND, UP, WILKSBARRE

university park (e.g.): UP-ARCHIT, UP-ARTSHUM, UP-BUSINES, DSL-UP

advanced search library: everybody


Indexing logic:

IF 949m == ONLINE:
  availability = Online
ELIF 949m in full list of libraries:
  availability = In the Library
ELIF 949m in the acquisitions list:
  availability = On Order

(note, acquisitions list libraries will ONLY be used for availability. the business function of finding out WHICH branch of acquisitions they're in is a Workflows job. However, we may have items on order/in processing which will show up in the Cat and should display appropraitely)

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