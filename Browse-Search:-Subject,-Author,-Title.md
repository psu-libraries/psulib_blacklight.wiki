Browse search is an advanced research tool which allows power users and library workers (and others who stumble on it) to navigate through our collections in different ways.

## About How Browse is Used

...and why it's important

- **Subject:** Because cataloging practice suggests using the most specific form of a subject and most non-catalogers don't have subjects memorized, subject browse is a good way to get a big picture. This is often used by experts and can be important for library workers assisting patrons. For example, if I [browse search "immigration" in Princeton's catalog](https://catalog.princeton.edu/browse/subjects?search_field=browse_subject&q=immigration), I can see "Immigration enforcement--Corrupt practices" and "Immigration enforcement--Corrupt practices--Mexican-American Border Region" in my first page of results. I had no idea that "Corrupt practices" as a subdivision until I made that search and this would be very helpful if I were trying to help a patron find out more about that subject.
- **Author:** Because we use controlled values for author names, this can be very helpful for finding the exact author you're looking for. It's another good one for power users and helping patrons. This should allow for wildcard/stemmed search of author names, e.g. Sanders, E*.
- **Title:** While not as useful since we have a really good title search, this still has utility when we want to deal with items which have very common words in the title. What would be most useful here might be the left-anchored search so that people can put in common-word/one-word titles & the like and then get an alphabetically-ordered list of results.

## Indexing Subjects

We will use the fullest form of the subject for Browse, probably using something like `subject_facet`.

## Indexing Authors

We will index the full value of the 110/111/100 or 710/711/710. This seems to be combined in `all_authors_facet`.

## Indexing Title

We will index the MARC 245ab for the title field. We have it in `title_245ab_tsim`, but we use `title_sort` which is configured as a facet but not in the Solr response. 

## Searching to Browse 

We match from beginning of the string and the results will be alphabetical. So "Immigr" would return something like: https://catalog.princeton.edu/browse/subjects?search_field=browse_subject&q=immigr

## Displaying Browse Results

In results, we put a couple items before the field so that people understand they're in the middle of thing and can navigate between them. Display numbers of results next to each so that people have an idea of how many they're going to be looking at. This is most important for subject, but would be useful for author.

Results ordering: alphabetical.

### Subject

Because we get so many subdivisions of the same subject, Adam proposed we look at nesting under subdivisions so you can expand. So assuming we only had the subjects:

```
African Americans—Social conditions—Sources
African Americans—Social life and customs—Sources
African Americans—History—Sources
```

we would have something like:

- African Americans +
  - History +
    - Sources
  - Social conditions +
     - Sources
  - Social life and customs +
     - Sources
 
How would we deal with these links for search? Similar to how we would in the actual record where if you click African Americans you get everything that begins with that? We use subject_facet for these results, so we should be able to integrate this.

### Author

List each unique author name form with a link to the author_facet search and the number of results for each next to it. Example search results for Warren, Elizabeth:

```
  Warren, Elinor Remick, 1900-1991 (15)
  Warren, Eliza Spalding, 1837-1919 (6)
  Warren, Elizabeth (23)
  Warren, Elizabeth, 1927- (13)
  Warren, Elizabeth, 1930- (1)
  Warren, Elizabeth, 1934- (4)
  Warren, Elizabeth, of Woodbridge (5)
  Warren, Elizabeth V. (10)
  Warren, Elizabeth (Violinist) (1)
  Warren, Elizabeth von Till (1)
  Warren, Elliot (1)
  Warren, Emily Stanley (1)
  Warren, Emlyn (2)
  Warren, Emma (1) 
```

### Title

Let's consider doing it similarly to Princeton, where it's a simple left-anchored search labeled as "Title Starts With."

### In Other Catalogs

- https://catalog.princeton.edu/browse/subjects?search_field=browse_subject&q=immigration
- https://iucat.iu.edu/browse?utf8=%E2%9C%93&q=immigration&type=subject
- https://newcatalog.library.cornell.edu/browse?authq=quilting&start=0&browse_type=Subject