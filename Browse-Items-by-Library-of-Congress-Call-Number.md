The Call Number is used to organize books and similar materials on the shelf and group like items in their primary topical area/with other books. Browsing by Call Number is similar to shelf browse and one way to find books related to the book in which one was interested. The most common Call Number comes from the Library of Congress (LC) and is used for most materials. Because PSU Libraries' materials are spread across over two dozen physical libraries, this function would allow one to see related materials (including Annexed items) in ways which aren't possible in the current catalog (which requires one to limit browse to just the current library) or on the physical shelf.

Although we have other call number schemas, we can begin browse with LC Call Numbers. Note: It appears that Stanford's code for indexing can handle non-LC call numbers. This would actually be really good because we want to help people browse through other things. Let's start by seeing how many we can do and then revisit the rest.

## Indexing

Our indexing process will need to consist of identifying base call numbers; transforming them into a way that we can use them for search/browse and movement backward/forward.

### Identify Base Call Numbers

A base call number is the call number without any extra volume, number, etc. data. Identify one or more BASE call numbers for each record and use them for indexing.

For each record, take the 949a fields, cut off the extra stuff at the end, and determine the 1 or more base call numbers which should be assigned for search/browse purposes:

* If an item location `ONLINE`, ignore in this item call number processing
* Exclude the following exact words or forms (as qualified) from base call numbers:
  * Beginning with `xx(` which are system-generated placeholders.
  eg. xx(32861539.1) - this should only happen for things being acquired and cataloged and so our criteria of "In the Library" should exclude it. But if not, exclude it.
  * `Periodical` - exact word match
* If record has only one item, 949a is the base call number
* If record has more than one item, uniq the call numbers (949a)
  * If only one unique call number, this is the "base" call number
  * If more than one unique call number:
    * for each unique call number cut off the extra stuff at the end,
    ```
     VOL_PARTS = 'bd|tbd|ed|hov|iss|issue|jahrg|new ser|no|part|pts?|ser|shanah|[^a-z]t|v|vols?|vyp'
     ADDL_VOL_PARTS = [
      'bklet', 'box', 'carton', 'cass', 'fig', 'flat box', 'grade', 'half box',
      'half carton', 'index', 'large folder', 'large map folder', 'lp', 'maps',
      'map folder', 'mfilm', 'mfiche', 'os box', 'os folder', 'pl', 'reel',  'series',
      'sheet', 'slides', 'small folder', 'small map folder', 'suppl', 'text', 'tube'
     ]
    ```
    * uniq call numbers, 
    resulting call numbers are the "base" call numbers, process accordingly

### Call Number Types

949w field

| Code | Type | notes | URLs for guidance |
| --- | --- | --- | --- | 
| LC | Library of Congress | most widely-used | https://www.ipl.org/div/farq/deweyFARQ.html (scroll down); https://usg.edu/galileo/skills/unit03/libraries03_04.phtml; https://libguides.mit.edu/callnumbers |
| LCPER | Library of Congress Periodicals | for these purposes consider identical to LC | see above |
| ASIS | local | think "as is." this covers a wide range of call number types | we have some internal documentation but this covers many types of call number |
| DEWEY | Dewey Decimal | less widely used than LC here | https://guides.library.appstate.edu/dewey |
| NLM | National Library of Medicine | often similar to LC | https://research.lib.buffalo.edu/national-library-medicine-call-numbers |
| SUDOC | Superintendent of Documents classification (SuDoc) | US government documents classification | https://www.fdlp.gov/about-fdlp/22-services/929-sudoc-classification-scheme |


### Example Records for Call numbers

These examples reflect the logical order described above. Links are prefixed with the _kind_ of call numbers. 

####  Records with one item

These require no additional processing to identify the base call number.

| Title | Base Call # | All Call #s | Classification Type |
| --- | --- | --- | --- |
| [El paria Mexicano](https://catalog.libraries.psu.edu/catalog/28034062) | PQ7298.413.A468P37 2018 | PQ7298.413.A468P37 2018 | LC |
| [Readers' theater. Grade 3 [kit].](https://catalog.libraries.psu.edu/catalog/8398041) | LB1573.7.R427 2012 Gr.3 | LB1573.7.R427 2012 Gr.3 | LC |
| [Total [kit] : teacher organized training for acquisition of language](https://catalog.libraries.psu.edu/catalog/1613181) | LB1139.L3T6 1986 plans | LB1139.L3T6 1986 plans | LC |
| [Reader's theater [kit] : how things are made](https://catalog.libraries.psu.edu/catalog/6598697) | LB1525.3.W552 2009 KIT2 | LB1525.3.W552 2009 KIT2 | LC |
| [Consumer-operated services [kit]](https://catalog.libraries.psu.edu/catalog/9491885)  | HE 20.427:C 76/2/KIT | HE 20.427:C 76/2/KIT. | SUDOC |
| [Data sources for parameters used in predictive modeling of fire growth and smoke spread [microform]](https://catalog.libraries.psu.edu/catalog/8890653) | C 13.58:85-3223 | C 13.58:85-3223 | SUDOC |
| [Juba dance [sound recording]](https://catalog.libraries.psu.edu/catalog/12559915) | Disc M14-34 | Disc M14-34 | ASIS |
| [Beholden by sight](https://catalog.libraries.psu.edu/catalog/27984930) | Thesis 2019bMoore,A | Thesis 2019bMoore,A | ASIS |
| [Laboratory measurements of permeability reduction in naturally occuring shear bands formed in unlithified sands [electronic resource]](https://catalog.libraries.psu.edu/catalog/6683621/)  | Thesis 2010mPerez,E | Thesis 2010mPerez,E  | ASIS |

#### Records with more than one item but ONE unique call number

(sometimes at more than one location) This unique call number is the base call number.

| Title | Base Call # | All Call #s | Classification Type | URL |
| --- | --- | --- | --- | --- |
| Beginners : the joy and transformative power of lifelong learning | BF637.S4V375 2021 | BF637.S4V375 2021 x 2 | LC | https://catalog.libraries.psu.edu/catalog/32525466 |
| America's religious wars : the embattled heart of our public life | BL65.P7S26 2019 | BL65.P7S26 2019 x 2 | LC | https://catalog.libraries.psu.edu/catalog/27684100
| Wolf pack | PS3552.O87658W65 2019 | PS3552.O87658W65 2019 x 2 | LC | https://catalog.libraries.psu.edu/catalog/26474082 |
| Born in the USA [videorecording] : Muslim Americans | 63033 VHS | 63033 VHS x 2 | ASIS | https://catalog.libraries.psu.edu/catalog/2435508 |
| Finansy sot͡sialisticheskoĭ promyshlennosti | 332.094K634f | 332.094K634f x 2 | DEWEY | https://catalog.libraries.psu.edu/catalog/1161035 |

#### Records with multiple call numbers but ONE base call number

| Title | Base Call # | All Call #s | Classification Type | URL |
| --- | --- | --- | --- | --- |
| Gesammelte Werke | PT2440.N4 1985 | PT2440.N4 1985 Bd.1 Tbd.1; PT2440.N4 1985 Bd.1 Tbd.1 | LC |  https://catalog.libraries.psu.edu/catalog/1517657 |
| Daily life of African Americans in primary documents | E185.86.D34 2021 | E185.86.D34 2021 v.1; E185.86.D34 2021 v.2; E185.86.D34 2021 v.1; E185.86.D34 2021 v.2 | LC | https://catalog.libraries.psu.edu/catalog/32861539 |
| Nutrient requirements of swing | SF396.5.N87 | SF396.5.N87 2012; SF396.5.N87 1953; SF396.5.N87 1959; SF396.5.N87 1964; SF396.5.N87 1968; SF396.5.N87 1973; SF396.5.N87 1979; SF396.5.N87 1988; SF396.5.N87 1998 | LC | https://catalog.libraries.psu.edu/catalog/285275 |
| Applied linguistics review | P129.A67 | P129.A67 v.1 2010; P129.A67 v.2 2011 | LC | https://catalog.libraries.psu.edu/catalog/6514822 |
| [Ukraine 1:25 000 topographic map set] | G7101.C2 s25.V4 | G7101.C2 s25.V4 Bulganak; G7101.C2 s25.V4 Eltigen; G7101.C2 s25.V4 Kap Shelesnyj Rog; G7101.C2 s25.V4 Kap Takyl; G7101.C2 s25.V4 Kertsch; G7101.C2 s25.V4 Kossa Tschuschka; G7101.C2 s25.V4 Kutschugury; G7101.C2 s25.V4 Ljachowka; G7101.C2 s25.V4 Saporoshskaja; G7101.C2 s25.V4 Weselowka; G7101.C2 s25.V4 Wyschestebliewskaja | LC | https://catalog.libraries.psu.edu/catalog/5622587 we might have to add some kind of exceptions for a handful of records? |
| Newsletter of the Jewish Right | Microfilm D289 | Microfilm D289 reel.65; Microfilm D289 reel.165 | ASIS | https://catalog.libraries.psu.edu/catalog/2729497 |
| American economic journal. Economic policy | HD87.A515 | HD87.A515 v.3 no.1-2 2011; HD87.A515 v.3 no.3-4 2011; HD87.A515 v.4 no.1-2 2012; HD87.A515 v.4 no.3-4 2012; HD87.A515 v.5 no.1-2 2013; HD87.A515 v.5 no.3-4 2013; HD87.A515 v.6 no.1-2 2014; HD87.A515 v.6 no.3-4 2014; Periodical; Periodical | LC | https://catalog.libraries.psu.edu/catalog/4670378 (note, it only has ONE base call number because we are excluding "Periodical" see below) |

#### Records with multiple BASE call numbers

| Title | Base Call #s | All Call #s | Classification Type | URL |
| --- | --- | --- | --- | --- |
| Legislative manual, state of Washington | JK9271.A201; Micro 4 PER | JK9271.A201 2019/20; JK9271.A201 2021/22; Micro 4 PER | LC / ASIS | https://catalog.libraries.psu.edu/catalog/478106 |
Archaeology and the religion of Israel | BS1180.A34 1956; 220.091Al15a 1956; BS1180 A342a 1956 | BS1180.A34 1956; 220.091Al15a 1956; BS1180 A342a 1956 | LC / DEWEY / NLM | https://catalog.libraries.psu.edu/catalog/2488 |



## Data Ordering for Display & Search

Output should be searchable _and_ navigable.

Ordering should look like:

- KS 1002 .A59 2000 
- KS 1002 .A59 2005
- KS 1002 .A59a 1960
- KS 1002 .A64 2021


Dewey:

- 746.46 CAR
- 746.46 CHA
- 746.461 BRI
- 746.4612 CAR
- 746.4613 BRI

SUDOC:

- HE 20.427:B 87/4/2008 
- HE 20.427:C 76/2/KIT. 
- HE 20.427:H 33 
- HE 20.427:H 75/PACK. 
- HE 20.427:IL 6/KIT 
- HE 20.427:IN 7 

ASIS:

- Microfilm D302 
- Microfilm D323 
- Microfilm F401 
- Microfilm F402 
- Microfilm F402a

Stanford did this as a kind of encoded figure. We might also find a way (or a gem?) to sort the call # itself. Decision to make: How do we handle spacing within the call # (and how do we handle it for search?).

Search results will land us in the middle of (or a few results into) a browse result. Therefore we will need to build an index so that a call number is searchable (e.g. NK 9112) and we can move forward and backward. This link is an example of what that actually looks like in the CAT right now: https://cat.libraries.psu.edu/uhtbin/cgisirsi/x/0/0/57/25?&searchdata1=NK%209112&library=UP-PAT&class=LC&shadow=NO&item_type=&location=&icat1=&icat2=&maxskip=50&user_id=WEBSERVER

## Display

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

Resources:
- https://github.com/sul-dlss/searchworks_traject_indexer/pull/42
- Indexer including shelfkeys: https://github.com/sul-dlss/searchworks_traject_indexer/blob/master/lib/traject/config/sirsi_config.rb 
- Call # and shelfkey  parsing: https://github.com/sul-dlss/searchworks_traject_indexer/tree/master/lib/call_numbers and accompanying spec: https://github.com/sul-dlss/searchworks_traject_indexer/tree/master/spec/lib/call_numbers
- https://github.com/sul-dlss/searchworks_traject_indexer/blob/master/spec/lib/traject/config/item_info_spec.rb 
- examples from LC/Dewey/etc in solr docs: https://github.com/sul-dlss/searchworks_traject_indexer/tree/6ba6cbaf3453267a4a02dacdb368ac0c1542a158/spec/fixtures/files/solrmarc_example_docs 
- https://github.com/sul-dlss/SearchWorks/search?q=shelfkeys
- Regex example: https://github.com/sul-dlss/searchworks_traject_indexer/blob/master/lib/call_numbers/call_number_base.rb
 
