MARC records include a primary language and supplemental language data. For faceting and initial release language display we will include only the primary language. In future releases, we may include secondary languages in additional fields.

The current Cat only displays the supplemental language data in an unprocessed field, e.g.:

`Language codes:    eng fre por spa eng fre por spa eng` in https://cat.libraries.psu.edu/uhtbin/cgisirsi/x/0/0/57/5/0?searchdata1=25070225%7BCKEY%7D&searchfield1=GENERAL%5ESUBJECT%5EGENERAL%5E%5E&user_id=WEBSERVER

with no distinction of types, which means it's not a high priority for inclusion. Instead, we will use the Language Note field to add additional context, see [indexing notes](https://github.com/psu-libraries/psulib_blacklight/wiki/Note-Fields-Index-and-Display).

# Language Fields

The first table contains the primary field which we will use for main facet/advanced search/primary display.

| MARC Field | subfield | description |
| --- | --- | --- |
| 008 | [35-37] (character position, not subfield) | The 3-letter code for the primary language of the work is in this character position in the 008 field. We will use it for our faceting and display |

And for the sake of completeness, the following fields are offered and can be followed up on here: Full documentation: https://www.oclc.org/bibformats/en/0xx/041.html

| MARC Field | subfield | description |
| --- | --- | --- |
| 041 | a | Language code of text/sound track or separate title |
| 041 | d | Language code of sung or spoken text |
| 041 | j | Language code of subtitles or captions |
| 041 | h | Language code of original |
| 041 | b | Language code of summary or abstract |
| 041 | e | Language code of librettos |
| 041 | f | Language code of table of contents |
| 041 | g | Language code of accompanying material other than librettos |
| 041 | k | Language code of intermediate translations |
| 041 | m | Language code of original accompanying materials other than librettos |
| 041 | n | Language code of original libretto |

## Traject and MARC_Languages

The `marc_languages` function translates the language codes to English names of the languages. This will work for data from the `008[35-37]` or `041` subfields, which should all be using the same language codes.

## Language Fields for Facet

Language as indexed from `008[35-37]` is the sidebar facet field.

## Language Fields for Advanced Search

Language won't be a field in Keyword search but will be in Advanced Search.

## Language Fields for Display

In full-record page, display language labeled as `Language`. Remove default link to faceted search, as only searching by language isn't actually very helpful.