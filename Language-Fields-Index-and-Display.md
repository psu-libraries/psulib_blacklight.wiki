MARC records include a primary language and supplemental language data. For faceting and initial release language display we will include only the primary language, which is found in the fixed fields. In future releases, we may include secondary languages in additional fields.

The current Cat only displays the supplemental language data in an unprocessed field, e.g.:

`Language codes:    eng fre por spa eng fre por spa eng` in https://cat.libraries.psu.edu/uhtbin/cgisirsi/x/0/0/57/5/0?searchdata1=25070225%7BCKEY%7D&searchfield1=GENERAL%5ESUBJECT%5EGENERAL%5E%5E&user_id=WEBSERVER

with no distinction of types, which means it's not a high priority for inclusion. Instead, we will use the Language Note field to add additional context, see [indexing notes](https://github.com/psu-libraries/psulib_blacklight/wiki/Note-Fields-Index-and-Display).

# Language Fields

The first table contains the primary field which we will use for main facet/advanced search/primary display.

| MARC Field | subfield | description |
| --- | --- | --- |
| 008 | [35-37] (character position, not subfield) | The 3-letter code for the primary language of the work is in this character position in the 008 field. We will use it for our faceting and display |

Eventually, we may consider whether it would be useful to index options for subtitles/captions. However, as a rule, 041 subfields are not going to be useful for our work. The subtitle/caption field is being recorded for reference.

| MARC Field | subfield | description |
| --- | --- | --- |
| 041 | j | Language code of subtitles or captions |

## Language Fields for Facet

Language as indexed from `008[35-37]` is the sidebar facet field. The language codes are translated to English names of the languages.

## Language Fields for Advanced Search

Language won't be a field in Keyword search but will be in Advanced Search.

## Language Fields for Display

In single item page, display language facet labeled as `Language`.