
This includes titles of the work itself and other kinds of titles which may be searched for, such as series titles.

Some goals of title indexing:

1. Display title, subtitles, related and additional titles (e.g. uniform title, series title)
2. Search an aggregation of titles (e.g. search covers title, subtitle, series title, uniform title, etc.) Some decisions to be made here include whether to make related titles part of the search or not.
   
Notes for indexing/display:

- In titles, retain punctuation.
- Title display `245abcfgknps` including vernacular. These should be used for the main title on a record page and the linked title in a search result. Vernacular must be displayed in search result snippets
- Uniform title display `130adfklmnoprs:240adfklmnoprs:730ail` including vernacular. Uniform titles are a common way of referring to a work which can be called many things.
- Additional titles display `210ab:246iabfgnp:247abcdefgnp:740anp` including vernacular. These include subtitles former titles, and uncontrolled versions of the title.
- title_tsim 245a - first part of title. Can/should be used for exact matches and for general title index
- title_display / title_vern_display - 245a. May want to deprecate.
- Added entries `title_added_entry_tsim` are relevant for title searching. In searching limited to title, we include added entries but not related titles. Related titles `title_related_tsim` are included in general keyword search and also display in the record.


