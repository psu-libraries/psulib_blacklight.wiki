We are separating two or three kinds of URLs (`856u`) for display/use in records: fulltext, version or partial, and supplemental URLs. When coded correctly, URLs can be identified by the following factors. Updated 6/18 to change ordering so that we can include `4*` as a backup if not *1 or *2.

| 856 indicator | type of link | single record label | results label |
| --- | --- | --- | --- |
| `*1` | Version/Partial - version of the resource (sometimes this is used to link to a digitized version of the resource, which is normally `*0`) | Online Version | not displayed |
| `*2` | Supplemental (this may be a finding aid) | Online Supplement | not displayed |
| `*0` OR `4*` or `  ` (null null) | Fulltext unless `z` or `3` contain magic words `(addendum, appendices, appendix, appendixes, cover, excerpt, executive summary, index)` that suggest it isn't. Note (2020-11-30): two null indicators could mean anything, so this is erring on providing the link as prominently as possible and individual records can be fixed if we get complaints that they go to something other than full. | Access Online | Access Online |
| `*0` OR `4*` | Version/Partial if `z` or `3` contain magic words `(addendum, appendices, appendix, appendixes, cover, excerpt, executive summary, index)` that suggest it isn't fulltext. | Online Version | not displayed |

## Indexing

No indexing, just storing, because searching by URL just isn't a thing.

## Link Text and Display

In our MVP, we used the domain as the link text. See [this record's JSTOR link for an example](https://catalog.princeton.edu/catalog/10459748). As we enhance online access display, we'll add display of link labels and notes.

### Repetition

While best practice would have only one `u`, one `y`, one `z`, and one `3`, only `3` is non-repeatable. This means a record could, in theory, have more than one link, text, or description. In theory, repetition should be done in sets. If it contains more than 1 set, these should be done as pairs following each `u`, e.g. `|u |y |z |u |z` etc.

Recommend handling these as an array (or as an array if more than 1 exists -- but a straight-up array might avoid more testing) and pairing link[0] with label[0] and description[0], link[1] with label[1] and description[1], etc. Is there a way to account for sets?

Poor data entry _could_ mean that link[1] should go with label[0] and description[0] but if we receive reports of these, we will pass on the entry to cataloging to split out the 856 fields.

### Link Label and Note Fields

| MARC field | use for | description |
| --- | --- | --- |
| 8563 | link context | text to display before link |
| 856y | link label | text intended for use as a label |
| 856z | link note | text intended for additional context about the link |

All subfields are _optional_ and a field may contain either or both. Both `y` and `z` MAY repeat. For 856z, we can simply concatenate any repeated fields with a space. For 856y, we should only use one value. 

### Display

Field order if all three exist, see logic below for if label/note don't exist:

`3: <a href="u">y</a>, z`

If the 856 contains a `3` (and it can only contain 1), display it before the link, followed by a colon and space. Otherwise do not prefix the link..

The following four possibilities are based on whether there's a link label and/or a link note.

1. No link label, no link note: use MVP default of displaying the domain.
2. Link label, no link note: use link label.
3. No link label, link note: use MVP default of displaying the domain, _followed by the link note_.
4. Link label, link note: use link label as label for link, follow with link note. 