## Definitions

**Library**: Libraries are the higher-level library, whether Arts & Humanities (located within Pattee) or Pattee generally or campus such as Berks. [_requesting clarity on this_: libraries are all branch and subject libraries plus the buildings of Pattee and Paterno?]

**Location**: Locations are very specific and may be a floor, a particular shelf, a collection, a drawer, or an administrative code like LOST-FIX.

**Library Group**: There are also library groups, such as all UP libraries, or libraries + Annex (see below).

## How to handle these in Blacklight

### Libraries

* Limit search to Library in sidebar facets
* Search by Library in Advanced Search

Note: in the current catalog, faceting to library includes Annex materials. Ruth should talk to librarians and access services about usage and figure out how we want to integrate it. As product owner, Ruth is 100% against including without some kind of indicator/way to turn it off, but this could be an autochecked "Annex" box which users can uncheck to turn off.

### Locations

* Search by Location in Advanced Search

Right now, we have far more Locations than are actually practical to display. Because Locations are added frequently, we will want to use an _Exclude_ list for this vs. an include list. Exclude things like LOST-FIX, general stacks, etc. 

Kinds of locations which people have responded to say they use:

* Niche locations like Education Library Kits [_question_: shouldn't this be a format or some other thing?]
* Locations as collections, SCL and Archives (and special collections at other campuses)
* Leisure reading collections at locations
* Specialized maps stuff, e.g. Sanborn collection

### Data Sources

From each item:

`949m` - library code  
`949l` - location code  