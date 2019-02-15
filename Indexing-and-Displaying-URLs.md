We are separating two or three kinds of URLs (856) for display/use in records: fulltext, version or partial, and supplemental URLs. When coded correctly, URLs can be identified by the following factors:

| 856 subfields | type of link | index as | label |
| --- | --- | --- | --- |
| *0 | Resource | fulltext url | Access Online |
| *1 | Version of the resource (sometimes this is used to link to a digitized version of the resource, which is normally *0) | version url | Access Online |
| *2 | Related resource (this may be a finding aid) | supplemental url | View More Online |

## Indexing

We will want to index these three kinds of URLs separately so that we can display them all on single item view but only fulltext on the search results page.

Note, this should just be indexed for display, not search, because searching by URL just isn't a thing.

## Display

Link Text:

While the 856 fields are supposed to include link text, this text varies so widely that it's rarely useful. Instead, it might be more helpful to come up with standardized link display text. I would suggest we start with the domain of the website to which it's linking. See [this record's JSTOR link](https://catalog.princeton.edu/catalog/10459748). Some catalogs have more advanced links, which include a name and even icon for the target website. That's not an MVP feature but we may consider it.

Testing needed:

for the enormous serials solutions links, we'd want to just reduce the URL to serialssolutions.com. We'd have to see about how other websites/urls behave.

### Search Results Display

In search results, display link to fields which come from `*0`.

### Single Record Display

Combine `*0` and `*1` for display as Access Online.

Display `*2` as View More Online.

