Question by/for Ruth: Should we just not trim unless there's more than one item on a record? Does the code already do that? That would take care of a lot of the issues I think...

The Call Number is used to organize books and similar materials on the shelf and group like items in their primary topical area/with other books. Browsing by call number is similar to shelf browse and one way to find books related to the book in which one was interested. The most common Call Number comes from the Library of Congress (LC) and is used for most materials. Because PSU Libraries' materials are spread across over two dozen physical libraries, this function would allow one to see related materials (including Annexed items) in ways which aren't possible in the current catalog (which requires one to limit browse to just the current library) or on the physical shelf.

Although we have other call number schemas, we can begin browse with LC Call Numbers. Note: It appears that Stanford's code for indexing can handle non-LC call numbers. This would actually be really good because we want to help people browse through other things. Let's review/confirm in the code.

## Indexing

If a record has more than 1 _Base_ Call # it would need to appear at the appropriate place for each Base Call #. This may include 2 records with slightly different LC Call #s as well as those where one is LC and one is local/Dewey/SUDOC/other

### Criteria

The first criteria would be that a thing is "In the Library." (I checked our actual code for the Access facets and the criteria for this is the same, so we can just reuse that facet.) BUT because this will need to work with individual item fields, we'll need to run a second check to be sure that individual items aren't in ONLINE, where the call # is just "Online" and can't be organized or ON-ORDER where the call # is something like xx(32861539.1) and has no meaning.

After Standford data review, I'm striking the below to suggest we start with seeing how much we CAN do and leaving out what we can't. ~~Not every "In the Library" thing will be indexed this way. In the long term we may want to add Dewey/Government Doc (SUDOC) search & browse, but for the release we will focus on books which have LC call numbers.~~

~~Call Number Syntax~~

We will want to identify the one or more BASE call numbers for each record. A base call number is the call number without any extra volume, number, etc. data. 

~~Base call number will contain~~

~~1. 1-3 letters~~
~~2. 1-? numbers (I think 1-4/5, but we could regex match for higher)~~
~~3. Possible decimal followed by more numbers~~
~~4. "Cutter" which is a decimal, then a letter and 1-4 numbers (possibly ending with lower-case letter)~~
~~5. Possible additional letter followed by 1-4 numbers (and a possible lower-case letter)~~
~~6. Year~~

~~It may then be followed by:~~

~~* a second year (this is most common in journals, when it started publication in 1968 but this is the 1970 journals bound together)~~
~~* a volume or number or both~~
~~* disc numbers~~
~~* similar information~~

For each record, we'll want to take the 949a fields, cut off the extra stuff at the end, and determine the 1 or more base LC Call Numbers which should be assigned for search/browse purposes. See "Sample Records" below for examples.

Some guides to the LC Call No.

- https://www.ipl.org/div/farq/deweyFARQ.html (scroll down)
- https://usg.edu/galileo/skills/unit03/libraries03_04.phtml
- https://libguides.mit.edu/callnumbers

Other call numbers are mostly local practice so there are some of those below too.

#### Example Call Numbers

Each of these items is a list from _one_ record, which may have multiple copies with the exact same call no, e.g. 20 copies with `E181.W46 2000` or they may have one item or they may have lots of different items disambiguated by the ending of the call numbers:

- **E181.W46 2000**: E181.W46 2000
- **Z693.3.A88E86 2019**: Z693.3.A88E86 2019
- **E185.86.D34 2021**: E185.86.D34 2021 v.1, E185.86.D34 2021 v.2
- **HD87.A515**: HD87.A515 v.3 no.1-2 2011, HD87.A515 v.3 no.3-4 2011, HD87.A515 v.4 no.1-2 2012, HD87.A515 v.4 no.3-4 2012
- **PT2440.N4 1985**: PT2440.N4 1985 Bd.1 Tbd.1, PT2440.N4 1985 Bd.1 Tbd.2
- **Microfilm D289**: Microfilm D289 reel.165, Microfilm D289 reel.6

(Ruth note: Mentally, I wonder if there's a way to handle trimming the end bits by taking the call #s and finding the least common denominator, but it would have to account for when there's two legit but different call numbers on the same record because they're in different locations. But we're more likely to need to rely on Stanford's set of various endings.)

#### Sample Records

These records have examples of things on the end which should be cut off the index for the record itself.

- Multiple volumes: https://catalog.libraries.psu.edu/catalog/32861539
- Multiple volumes/years: https://catalog.libraries.psu.edu/catalog/6514822
- Multiple volumes/no.s/years: https://catalog.libraries.psu.edu/catalog/4670378
- Multiple years: https://catalog.libraries.psu.edu/catalog/285275
- Two different LC call #s + a DDC #: https://catalog.libraries.psu.edu/catalog/2488
- Multiple volumes etc but in German!: https://catalog.libraries.psu.edu/catalog/1517657 (should be handled by our trimming)
- Map set with weird setup: https://catalog.libraries.psu.edu/catalog/5622587
- CD: https://catalog.libraries.psu.edu/catalog/26777644
- Microfilm: https://catalog.libraries.psu.edu/catalog/2729497
- Children's book with two different call #s: https://catalog.libraries.psu.edu/catalog/6195166 (Picture Books B682amy 2019, PZ7.B6586Amy 2019)
- Annexed VHS call #: https://catalog.libraries.psu.edu/catalog/2435508
- Record with ending that shouldn't be trimmed: https://catalog.libraries.psu.edu/catalog/8398041 (LB1573.7.R427 2012 Gr.3)
- Record with ending that shouldn't be trimmed: https://catalog.libraries.psu.edu/catalog/1613181 (LB1139.L3T6 1986 plans)
- Record with ending that shouldn't be trimmed: https://catalog.libraries.psu.edu/catalog/6598697 (LB1525.3.W552 2009 KIT2)
- Record with ending that shouldn't be trimmed: https://catalog.libraries.psu.edu/catalog/4881406 (TS146.H69 2005 DVD set.3)
- Record with ending that shouldn't be trimmed: https://catalog.libraries.psu.edu/catalog/4881322 (TS146.H69 2005 DVD set.4)
- Thesis: https://catalog.libraries.psu.edu/catalog/6683621 (Thesis 2010mPerez,E)
- Thesis: https://catalog.libraries.psu.edu/catalog/27984930 (Thesis 2019bMoore,A)

Examples without records yet:

- A 13.28:C 26 - this is a gov doc 
- 305.4097 BRE - Dewey Decimal System

Ok if we don't include Call Numbers that are Special Collections filing info (it's fine if some or all of these _do_ work):

- 2004-0005R VF 8-4 - https://catalog.libraries.psu.edu/catalog/2688549
- 9740 boxShare29 GST/AN/03/01
- MG 410 box01 GST/AP/01/03 - https://catalog.libraries.psu.edu/catalog/9918627
- MSVF AN 7607 - https://catalog.libraries.psu.edu/catalog/1824204


Not to include:
- xx(32861539.1) - this should only happen for things being acquired and cataloged and so our criteria of "In the Library" should exclude it.


## Data Ordering for Display & Search

Output should be searchable _and_ navigable.

Ordering should look like:

- KS 1002 .A59 2000 
- KS 1002 .A59 2005
- KS 1002 .A59a 1960
- KS 1002 .A64 2021

Stanford did this as a kind of encoded figure. We might also find a way (or a gem?) to sort the call # itself. Decision to make: How do we handle spacing within the call # (and how do we handle it for search?).

Search results will land us in the middle of a browse result. Therefore we will need to build an index so that a call number is searchable (e.g. NK 9112) and we can move forward and backward. This link is an example of what that actually looks like in the CAT right now: https://cat.libraries.psu.edu/uhtbin/cgisirsi/x/0/0/57/25?&searchdata1=NK%209112&library=UP-PAT&class=LC&shadow=NO&item_type=&location=&icat1=&icat2=&maxskip=50&user_id=WEBSERVER

## Information to Display

We should have: title, author, publication date, and image for the kind of bookshelf browse view. We'll also want to have a more normal title-based display for folks who might find that more useful (prominent image will be more helpful for some people/fields than others.).

### Faceting

We would want to be able to facet by Library so that people can also browse, for example, just records at Fayette or at PAMS. Default would be all libraries.

## Examples in Other Catalogs

- Stanford: https://searchworks.stanford.edu/browse?start=12570385&view=gallery
- NCSU: https://catalog.lib.ncsu.edu/browse?left=2&q=NK+9112&right=19&search_field=call_number&start=lc%3ANK.9112
- Princeton: https://catalog.princeton.edu/browse/call_numbers?start=7443706
- Cornell: https://newcatalog.library.cornell.edu/browse?authq=NK9112%20.H76%202020&browse_type=virtual

Stanford and NCSU are both Sirsi. Princeton has a different kind of browse display but it's got a helpful publication date info field so folks could disambiguate two editions. It could be a nice way to do our alt view.

Stanford also includes a box on the page for an item with a nearby on shelf gallery result. We might not immediately integrate that but it's a thing to consider for the future. We could start by include a "nearby on shelf" link.

Spoke with J.K. at Stanford, who shared the following:

They create shelfkey and reverse shelfkey. Shelfkey is used to query forward and the reverse backward (using the terms component). So whatever the starting doc is, they take the shelfkey and query the terms component for the next N terms (and same w/ the reverse shelfkey). So they have N reverse shelfkeys from "before" the current document and N shelfkeys "after" the current document. They use those keys to query solr to return documents. However, this was developed several interations of Solr ago so there might be a better built-in function than the "terms" one.

Some code references:
- https://github.com/sul-dlss/searchworks_traject_indexer/pull/42
- Indexer including shelfkeys: https://github.com/sul-dlss/searchworks_traject_indexer/blob/master/lib/traject/config/sirsi_config.rb 
- Call # and shelfkey  parsing: https://github.com/sul-dlss/searchworks_traject_indexer/tree/master/lib/call_numbers and accompanying spec: https://github.com/sul-dlss/searchworks_traject_indexer/tree/master/spec/lib/call_numbers
- https://github.com/sul-dlss/searchworks_traject_indexer/blob/master/spec/lib/traject/config/item_info_spec.rb 
- examples from LC/Dewey/etc in solr docs: https://github.com/sul-dlss/searchworks_traject_indexer/tree/6ba6cbaf3453267a4a02dacdb368ac0c1542a158/spec/fixtures/files/solrmarc_example_docs 
- and implemented: https://github.com/sul-dlss/SearchWorks/search?q=shelfkeys
