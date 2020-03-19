Browse search is an advanced research tool which allows power users and library workers (and others who stumble on it) to navigate through our collections in different ways.

## About How Browse is Used

...and why it's important

- **Call #:** Because we have many campuses and Annexes, call number browse will allow anyone at any location to browse our entire holdings in an area and create a virtual shelflist of our whole collection. (Note: in the Cat, we can only call number browse by one library at a time, so this will be a huge improvement for shelf browsing). This is probably the highest value browse we will create.
- **Subject:** Because cataloging practice suggests using the most specific form of a subject and most non-catalogers don't have subjects memorized, subject browse is a good way to get a big picture. This is often used by experts and can be important for library workers assisting patrons. For example, if I browse search "immigration" in Princeton's catalog, I can see "Immigration enforcement--Corrupt practices" and "Immigration enforcement--Corrupt practices--Mexican-American Border Region" in my first page of results. I had no idea that "Corrupt practices" as a subdivision until I made that search and this would be very helpful if I were trying to help a patron find out more about that subject.
- **Title:** Title browse is useful in two kinds of cases. First, left-anchored title search is a great way to do exact title matches while not being sure if it's under the full title or title/subtitle. Second, a simple view helps one fairly quickly narrow the item. Interestingly, this is one I've heard about from 2 professors (primarily in cases where they're searching very common titles). You can see it in the current cat by Quick Searching Begins With and selecting Title.
- **Author:** this is probably the lowest value browse on its own, however it can be very useful if you only remember the author's surname, for example. It's another good one for power users and helping patrons. Try in the current cat by searching "Tchai." It's slightly different than what we'll want to develop, but it lets one see the full form of Tchaikovsky's name (which can be spelled a zillion ways) and click through to search the cat for him.

The upside of adding browse for title and author is that we can easily work from what we're already indexing and once we work out Subject and Call #, these should be easy to add.

## Indexing for Browse

When indexing for browse, the fullest form of the Thing should be used. For example, browse index should only contain the fullest form of the subjects. Similarly, call number should be include the year (though not the individual volume number). If we want to facet, we can already do that for Subject/Call searches.

### Indexing Call Numbers

Call will be the most difficult to index. We don't want to create a different call number entry for every volume on a single record. At the same time, there may be the occasional record with two different LC Call numbers. We also want to base the call number browse on where the item is _shelved_ vs. the 090... which is often correct but may not exist, may not be correct, or may not have info like the publication year (which should be included IFF it's not a multi-volume instance).

Other Sirsi institutions:

- IU: doesn't index call for browse
- Stanford: From Stanford's indexing for browse call # https://github.com/sul-dlss/searchworks_traject_indexer/blob/1ccca37d6cf21854fb51a008a6a7c938d21ec021/lib/traject/config/sirsi_config.rb#L2175-L2187 (note, I'm not sure this is ALL of it)
- NCSU: need to contact, I didn't find an indexing repo on line for them.

### Indexing Subjects

We will only be indexing Library of Congress Subject Headings for browse (at this point).

- For each instance of `650 *0`
- Index the full field with -- (or em-dash) between each subfield
- Strip the period off the end.

for example, for the record https://catalog.libraries.psu.edu/catalog/1947968/marc_view, we would have:

```
Satanism—United States—Psychological aspects
Satanism—United States—Public opinion
Crime—United States—Public opinion
Public opinion—United States
Rumor—Case studies
```

Because we already do this, we should be easily able to create the Browse index. However, we will probably need to add a new field to Traject to index _only_ the LCSH ones as our current subject index includes additional cases (unless I'm missing an LCSH-only one).

### Indexing Titles

We will use the `title_245ab_tsim`.

### Indexing Authors

We will use the `author_tsim`.

## Searching to Browse 

[match beginning of string]

## Displaying for Browse

## Browse in Other Catalogs

### Call Number

- https://catalog.princeton.edu/browse/call_numbers?search_field=browse_cn&q=NK9112
- https://searchworks.stanford.edu/browse?start=950036&view=gallery
- https://catalog.lib.ncsu.edu/browse?around=lc%3ATT.0835.Q55--ISSUE000100042001&entry=NCSU2218715
- https://franklin.library.upenn.edu/catalog?utf8=%E2%9C%93&search_field=call_number_xfacet&q=nk+9112
- https://newcatalog.library.cornell.edu/browse?authq=NK9112+.E44+2011&browse_type=Call-Number

### Subject

- https://catalog.princeton.edu/browse/subjects?search_field=browse_subject&q=immigration
- https://iucat.iu.edu/browse?utf8=%E2%9C%93&q=immigration&type=subject
- https://newcatalog.library.cornell.edu/browse?authq=quilting&start=0&browse_type=Subject