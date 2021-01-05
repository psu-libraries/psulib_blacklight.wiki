Browse search is an advanced research tool which allows power users and library workers (and others who stumble on it) to navigate through our collections in different ways.

## About How Browse is Used

...and why it's important

- **Subject:** Because cataloging practice suggests using the most specific form of a subject and most non-catalogers don't have subjects memorized, subject browse is a good way to get a big picture. This is often used by experts and can be important for library workers assisting patrons. For example, if I browse search "immigration" in Princeton's catalog, I can see "Immigration enforcement--Corrupt practices" and "Immigration enforcement--Corrupt practices--Mexican-American Border Region" in my first page of results. I had no idea that "Corrupt practices" as a subdivision until I made that search and this would be very helpful if I were trying to help a patron find out more about that subject.
- **Author:** this is probably the lowest value browse on its own, however it can be very useful if you only remember the author's surname, for example. It's another good one for power users and helping patrons. Try in the current cat by searching "Tchai." It's slightly different than what we'll want to develop, but it lets one see the full form of Tchaikovsky's name (which can be spelled a zillion ways) and click through to search the cat for him. this could also allow for wildcard/stemmed search of author names, e.g. Sanders, E*

The upside of adding browse for Author and Subject is that we can easily work from what we're already indexing.

## Indexing Subjects

We will use the fullest form of the subject for Browse. We will only be indexing Library of Congress Subject Headings for browse (at this point).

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

We already have some of this going, but we will need to restrict to LCSH only as specified above and then the bigger change will be to how it's searched.

## Indexing Authors

We will use the `author_tsim` and `author_addl_tsim`.

## Searching to Browse 

We'll match the beginning of the string and we'll need to allow stemmed search. So "Immigr" would return something like: https://catalog.princeton.edu/browse/subjects?search_field=browse_subject&q=immigr

## Displaying Browse in Other Catalogs

- https://catalog.princeton.edu/browse/subjects?search_field=browse_subject&q=immigration
- https://iucat.iu.edu/browse?utf8=%E2%9C%93&q=immigration&type=subject
- https://newcatalog.library.cornell.edu/browse?authq=quilting&start=0&browse_type=Subject