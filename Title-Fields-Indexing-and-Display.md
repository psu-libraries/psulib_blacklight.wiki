
This includes titles of the work itself and other kinds of titles which may be searched for, such as series titles.

Some goals of title indexing:

1. Display title, subtitles, related and additional titles (e.g. uniform title, series title)
2. Search an aggregatation of titles (e.g. search covers title, subtitle, series title, uniform title, etc.) Some decisions to be made here include whether to make related titles part of the search or not.

Notes for indexing/display:

- In titles, retain punctuation.
- Title display `245abcfgknps` including vernacular. These should be used for the main title on a record page and the linked title in a search result. Vernacular must be displayed in search result snippets
- Uniform title display `130adfklmnoprs:240adfklmnoprs:730ail` including vernacular. Uniform titles are a common way of referring to a work which can be called many things.
- Additional titles display `210ab:246iabfgnp:247abcdefgnp:740anp` including vernacular. These include subtitles former titles, and uncontrolled versions of the title.
- title_tsim 245a - first part of title. Can/should be used for exact matches and for general title index
- title_display / title_vern_display - 245a. May want to deprecate.

The following comments may be broken down and inserted into traject to guide work and head sections...

```
# Titles
# 
# Relevant fields
# 245 - main title
# 130 / 240 / 730 - uniform title (a standardized form of the title with different intensities)
# 210 - abbreviated title
# 222 - key title
# 242 - translation of title by cataloging agency
# 246 - sub/alternate titles
# 247 - previous titles
# 700 - added entry name (not only title-related subfields should be displayed/etc.)
# 710 - added entry corporate names (same as above)
# 711 - added entry meeting name (same as above)
# 740 - uncontrolled/alternate title
# 
# Series Titles
#
# Series titles can cause some confusion, as they may contain keywords which aren't necessarily related to the series. For example, "Penguin History of Britain" will return in a title search for "Penguin" if it's part of the title search.
#
# 490a - the title of a series.
# 440a - deprecated same as 490a. We still have a lot of these, though, so if we index 490, we should index 440.
#
# Note: Asked Maryam about 400/410/411 subfield t, since these were deprecated about 20 years ago but we still have indexing set up for them
```

```
# Title Displays
#
# 245abcfgknps - main title for display
# 130adfklmnoprs:240adfklmnoprs:730ail - uniform titles (should display below main title if exist) - note that Stanford includes "first: true" on this to get only the first uniform title...
# 210ab:222ab:242abcnp:246iabfgnp:247abcdefgnp - alternative/abbreviated/key/sub/former titles (should display below uniform)
# 700ilktmnoprs3:710ilktmnoprs3:711ilktmnoprs3:730adfgiklmnoprst3:740anp - related titles.
#
# Vernacular: All titles should have vernacular paired elements. Main title vernacular must be displayed in all places where title is displayed.
```

```
# Titles for Search
#
# Title exact match: 245a (will just match the first part of a longer title)
# Primary title: 245abfgknps
# Title variants and subtitles: 210ab:222ab:242abcnp:246iabfgnp:247abcdefgnp
# Related titles: 505t:700lktmnoprs:710lktmnoprs:711lktmnoprs:730adfgklmnoprst:740anp:760st:762st:765st:767st:770st:772st:773st:774st:775st:776st:777st:780st:785st:786st:787st:790lktmnoprs:791lktmnoprs:792lktmnoprs:793adflktmnoprs:796lktmnoprs:797lktmnoprs:798lktmnoprs:799alktmnoprs
#
```