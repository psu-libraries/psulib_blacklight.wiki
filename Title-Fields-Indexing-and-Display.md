
This includes titles of the work itself and other kinds of titles which may be searched for, such as series titles.

Some goals of title indexing:

1. Display title, subtitles, related and additional titles (e.g. uniform title, series title)
2. Search an aggregation of titles (e.g. search covers title, subtitle, series title, uniform title, etc.) Some decisions to be made here include whether to make related titles part of the search or not.
   
## Title Search

## Title Display

- Main Title display `245abcfgknps` including vernacular. 
  These should be used for the main title on a record page and the linked title in a search result. Vernacular must be displayed in search result snippets
- Uniform Title display `130adfklmnoprs:240adfklmnoprs:730ai` including vernacular. 
  Uniform titles are a common way of referring to a work which can be called many things. These should display below Main Title if exist.
- Additional Titles display `210ab:246iabfgnp:247abcdefgnp` including vernacular. 
  These include abbreviated/sub/alternate/former titles - uncontrolled versions of the title.
- Related Title display `700ilktmnoprs3:710ilktmnoprs3:711ilktmnoprs3:730adfgiklmnoprst3:740anp` including vernacular.

Note: Vernacular: All titles should have vernacular paired elements. Main title vernacular must be displayed in all places where title is displayed.

Notes for indexing/display:
- In titles, retain punctuation.
- title_tsim 245a - first part of title. Can/should be used for exact matches and for general title index
- title_display / title_vern_display - 245a. May want to deprecate.
- Added entries `title_added_entry_tsim` are relevant for title searching. In searching limited to title, we include added entries but not related titles. Related titles `title_related_tsim` are included in general keyword search and also display in the record.


