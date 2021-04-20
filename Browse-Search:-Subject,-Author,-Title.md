Browse search is an advanced research tool which allows power users and library workers (and others who stumble on it) to navigate through our collections in different ways.

## About How Browse is Used

...and why it's important

- **Subject:** Because cataloging practice suggests using the most specific form of a subject and most non-catalogers don't have subjects memorized, subject browse is a good way to get a big picture. This is often used by experts and can be important for library workers assisting patrons. For example, if I [browse search "immigration" in Princeton's catalog](https://catalog.princeton.edu/browse/subjects?search_field=browse_subject&q=immigration), I can see "Immigration enforcement--Corrupt practices" and "Immigration enforcement--Corrupt practices--Mexican-American Border Region" in my first page of results. I had no idea that "Corrupt practices" as a subdivision until I made that search and this would be very helpful if I were trying to help a patron find out more about that subject.
- **Author:** this is probably the lowest value browse on its own, however it can be very useful if you only remember the author's surname, for example. It's another good one for power users and helping patrons. Try in the current cat by searching "Tchai." It's slightly different than what we'll want to develop, but it lets one see the full form of Tchaikovsky's name (which can be spelled a zillion ways) and click through to search the cat for him. this could also allow for wildcard/stemmed search of author names, e.g. Sanders, E*
- **Title:**

## Indexing Subjects

We will use the fullest form of the subject for Browse, probably using something like `subject_facet`

## Indexing Authors

We will index the full value of the 110/111/100 or 710/711/710. This seems to be combined in `all_authors_facet`

## Indexing Title

We will index the MARC 245ab for the title field. We have it in this `title_245ab_tsim` but not as a facet, so we may need to add that.

## Searching to Browse 

We'll match the from beginning of the string and the results will be alphabetical. So "Immigr" would return something like: https://catalog.princeton.edu/browse/subjects?search_field=browse_subject&q=immigr

## Displaying Browse Results

In results, let's put a couple items before the field so that people understand they're in the middle of thing and can navigate between them.

### Subject

### Author

### Title

### In Other Catalogs

- https://catalog.princeton.edu/browse/subjects?search_field=browse_subject&q=immigration
- https://iucat.iu.edu/browse?utf8=%E2%9C%93&q=immigration&type=subject
- https://newcatalog.library.cornell.edu/browse?authq=quilting&start=0&browse_type=Subject