The LC Call Number is used to organize (most) books and similar materials on the shelf and group like items in their primary topical area/with other books. Browsing by call number is similar to shelf browse and one way to find books related to the book in which one was interested. Because PSU Libraries' materials are spread across over two dozen physical libraries, this function would allow one to see related materials (including Annexed items) in ways which aren't possible in the current catalog (which requires one to limit browse to just the current library) or on the physical shelf.

Although we have other call number schemas, we can begin browse with LC Call Numbers. 

## Criteria for Indexing

The first criteria would be that a thing is "In the Library." (I checked our actual code for the Access facets and the criteria for this is the same, so we can just reuse that facet.)

Not every "In the Library" thing will be indexed this way. In the long term we may want to add Dewey/Government Doc (SUDOC) search & browse, but for the release we will focus on books which have LC call numbers.

## Indexing

Spoke with J.K. at Stanford, who shared the following:

They create shelfkey and reverse shelfkey. Shelfkey is used to query forward and the reverse backward (using the terms component). So whatever the starting doc is, they take the shelfkey and query the terms component for the next N terms (and same w/ the reverse shelfkey). So they have N reverse shelfkeys from "before" the current document and N shelfkeys "after" the current document. They use those keys to query solr to return documents. However, this was developed several interations of Solr ago so there might be a better built-in function than the "terms" one.

Some code references:
- https://github.com/sul-dlss/searchworks_traject_indexer/pull/42
- Indexer including shelfkeys: https://github.com/sul-dlss/searchworks_traject_indexer/blob/master/lib/traject/config/sirsi_config.rb 
- Call # and shelfkey  parsing: https://github.com/sul-dlss/searchworks_traject_indexer/tree/master/lib/call_numbers and accompanying spec: https://github.com/sul-dlss/searchworks_traject_indexer/tree/master/spec/lib/call_numbers
- https://github.com/sul-dlss/searchworks_traject_indexer/blob/master/spec/lib/traject/config/item_info_spec.rb 
- examples from LC/Dewey/etc in solr docs: https://github.com/sul-dlss/searchworks_traject_indexer/tree/6ba6cbaf3453267a4a02dacdb368ac0c1542a158/spec/fixtures/files/solrmarc_example_docs 
- and implemented: https://github.com/sul-dlss/SearchWorks/search?q=shelfkeys

### Questions

How does this handle the difference between multiple call #s on the same record? e.g. if one volume ends with v.1, one with v.2, etc. or they've got years at the end, e.g. 2018/2019/2020? In some cases, there may be two or three _different_ call #s on a record besides the ending one. So do we aggregate the call #s and slice off the ending bits that don't quite match, e.g. HV 2093.A3 2019 and HV 2093.A3 2020 become HV 2093.A3 but if HV 2120.B2 2020 is also on the record, we ??? Do we come up with regex to slice off? Does Stanford's code handle this?

Sample records with different kinds of complexity for testing:

- Multiple volumes: https://catalog.libraries.psu.edu/catalog/32861539
- Multiple volumes/years: https://catalog.libraries.psu.edu/catalog/6514822
- Multiple volumes/no.s/years: https://catalog.libraries.psu.edu/catalog/4670378
- Multiple years: https://catalog.libraries.psu.edu/catalog/285275
- Two different LC call #s + a DDC #: https://catalog.libraries.psu.edu/catalog/2488 (the LC is the focus here)
- Multiple volumes etc but in German!: https://catalog.libraries.psu.edu/catalog/1517657

There will also be cases where the call number is something weird like `xx(32861539.1)` - which is "Being Acquired by the Library" -- and perhaps that's the big part of it.

## Information to Display

We should have: title, author, publication date, and image for the kind of bookshelf browse view. We'll also want to have a more normal title-based display for folks who might find that more useful (prominent image will be more helpful for some people/fields than others.).

### Faceting

We would want to be able to facet by Library so that people can also browse, for example, just records at Fayette or at PAMS. Default would be all libraries.

## Examples in Other Catalogs

Stanford defaults to gallery view and this is the preferred view. It also includes a box on the page for an item with a nearby on shelf gallery result: https://searchworks.stanford.edu/browse?start=950036&view=gallery We might not immediately integrate that but it's a thing to consider for the future.