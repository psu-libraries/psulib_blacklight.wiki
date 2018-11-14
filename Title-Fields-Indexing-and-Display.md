
This includes titles of the work itself and other kinds of titles which may be searched for, such as series titles.

Some goals of title indexing:

1. Display title, subtitles, related and additional titles (e.g. uniform title, series title)
2. Search an aggregation of titles (e.g. search covers title, subtitle, series title, uniform title, etc.) Some decisions to be made here include whether to make related titles part of the search or not.

## Title fields

| marc field | description |
| :--- | :--- |
| 245 | main title | 
| 130 / 240 / 730 |  uniform title (a standardized form of the title with different intensities) |
| 210 |  abbreviated title |
| 222 | key title | 
| 242 | translation of title by cataloging agency |
| 246 | sub/alternate titles |
| 247 | previous titles |
| 700 | added entry name (not only title-related subfields should be displayed/etc.) | 
| 710 | added entry corporate names (same as above) |
| 711 | added entry meeting name (same as above) | 
| 740 | uncontrolled/alternate title | 
   
## Title Search

## Title Display
- Main Title display `245abcfgknps` including vernacular.   
  This should be used for the main title display on a record page and the linked title in a search result. Vernacular must be displayed in search result snippets.
- Uniform Title display `130adfklmnoprs:240adfklmnoprs:730ai` including vernacular.   
  Uniform titles are a common way of referring to a work which can be called many things. These should display below Main Title if exist.
- Additional Titles display `210ab:246iabfgnp:247abcdefgnp` including vernacular.   
  These include abbreviated/sub/alternate/former titles.  
- Related Title display `700ilktmnoprs3:710ilktmnoprs3:711ilktmnoprs3:730adfgiklmnoprst3:740anp` including vernacular.
  These include added entry titles and uncontrolled/alternate titles.
- Vernaculars
  All titles should have vernacular paired elements. Main title vernacular must be displayed in all places where title is displayed.

## Title Sort
- Using `marc_sortable_title`: 245 a and b, with non-filing characters stripped off.

## Notes for indexing/display:
- In titles, retain punctuation.???
- title_tsim 245a - first part of title. Can/should be used for exact matches and for general title index
- title_display / title_vern_display - 245a. May want to deprecate.
- Added entries `title_added_entry_tsim` are relevant for title searching. In searching limited to title, we include added entries but not related titles. Related titles `title_related_tsim` are included in general keyword search and also display in the record.



