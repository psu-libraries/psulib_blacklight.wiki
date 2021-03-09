We are separating two or three kinds of URLs (`856u`) for display/use in records: fulltext, version or partial, and supplemental URLs. When coded correctly, URLs can be identified by the following factors. Updated 6/18 to change ordering so that we can include `4*` as a backup if not *1 or *2.

| 856 indicator | type of link | single record label | results label |
| --- | --- | --- | --- |
| `*1` | Version/Partial - version of the resource (sometimes this is used to link to a digitized version of the resource, which is normally `*0`) | Online Version | not displayed |
| `*2` | Supplemental (this may be a finding aid) | Online Supplement | not displayed |
| `*0` OR `4*` or `  ` (null null) | Fulltext unless `z` or `3` contain magic words `(addendum, appendices, appendix, appendixes, cover, excerpt, executive summary, index)` that suggest it isn't. Note (2020-11-30): two null indicators could mean anything, so this is erring on providing the link as prominently as possible and individual records can be fixed if we get complaints that they go to something other than full. | Access Online | Access Online |
| `*0` OR `4*` | Version/Partial if `z` or `3` contain magic words `(addendum, appendices, appendix, appendixes, cover, excerpt, executive summary, index)` that suggest it isn't fulltext. | Online Version | not displayed |

## Indexing

No indexing, just storing, because searching by URL just isn't a thing.

## Link Text

In our MVP, we used the domain as the link text. See [this record's JSTOR link for an example](https://catalog.princeton.edu/catalog/10459748). As we enhance online access display, we'll add display of link labels and notes.

### Link Label and Note Fields

| MARC field | use for | description |
| --- | --- | --- |
| 856y | link label | text intended for use as a label |
| 856z | link note | text intended for additional context about the link |

Both subfields are _optional_ and a field may contain either or both. Both MAY repeat. For 856z, we can simply concatenate any repeated fields with a space. For 856y, we should only use one value.

### Display

The following four possibilities are based on whether there's a link label and/or a link note.

1. No link label, no link note: use MVP default of displaying the domain.
2. Link label, no link note: use link label.
3. No link label, link note: use MVP default of displaying the domain, _followed by the link note_.
4. Link label, link note: use link label as label for link, follow with link note. 

We will enhance display further when the item belongs to one of our digital collections (based on URL value) -- Ruth needs to find the URL values (2021-03-09)