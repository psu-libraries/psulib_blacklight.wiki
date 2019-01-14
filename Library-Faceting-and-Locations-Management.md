## Definitions

**Library**: Libraries are the higher-level library, whether Arts & Humanities (located within Pattee) or Pattee generally (not including the libraries it contains, but things like Pattee 3 Stacks) or campus such as Berks. Groupings of libraries are below.

**Location**: Locations are very specific and may be a floor, a particular shelf, a collection, a drawer, or an administrative code like LOST-FIX.

**Library Group**: There are also library groups, such as all UP libraries, or libraries + Annex (see below).

## How to handle these in Blacklight

We will follow the model of IU Cat in breaking things apart by Campus and by Library. e.g. https://iucat.iu.edu/?f%5Blibrary_group%5D%5B%5D=Bloomington&q=&search_field=all_field however we will not use prefixes/suffixes. The 949m library code will power both of them. Campuses will consist of University Park, all commonwealth campuses, Hershey, and Dickinson. Libraries will be all university park libraries, Penn State Law, and the general Pattee stacks (AFAIK Paterno has no general stacks and thus will not appear).

Annex: We need to be able to either search in the Annex OR add Annexed results to our search. Initial plan is to put it in the campus section, since both Campus and Library will use OR faceting vs. AND. Therefore, one should always be able to add "or the Annex." This will likely require more user testing as we move forward.

**Campus:**
- [Annex? either checkbox or field]
- UP
- Commonwealth List
- Hershey
- Dickinson

**Library:**

- (use list here University Park Libraries) https://libraries.psu.edu/about/libraries update stuff like microforms and - whatnot (NOT NEWS)
- Pattee Stacks
- Penn State Law

### Indexing Libraries

`949m` - library code  

* Limit search to Campus or Library in sidebar facets
* Search by Campus or Library in Advanced Search

Note: in the current catalog, faceting to library includes Annex materials. Ruth should talk to librarians and access services about usage and figure out how we want to integrate it. As product owner, Ruth is 100% against including without some kind of indicator/way to turn it off, but this could be an autochecked "Annex" box which users can uncheck to turn off.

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

These exist in The Cat but we may not do much with them here. However, they may be useful for hierarchical display or for powering something like turning on the annex search.