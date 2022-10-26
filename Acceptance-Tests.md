Note: due to the fluid nature of the catalog, in many cases we can't come up with the exact results we expect. Instead, these results spell out catkeys which we expect to be returned in the search results. If they should be among top results, that's specified. Most will happen to be among top results, but their ranking might look different in 5 years of collecting/weeding. These may need to be periodically audited.

# Basic Search

## Keyword searching

_Search box at the top of page with Keyword selected_ 

`?search_field=all_fields&q=`

### Feature: Known item keyword search by title (basic)

term: `Amish Quilts`

results include: 11530547 & 11332882

within: top 20 results
  
### Feature: Known item keyword search by series title

term: `Black studies & critical thinking`

results include: 22861017, 22861022, & 9486620

### Feature: Known item keyword search by catkey

When I keyword search for a catkey: `4436334`

results include: 4436334

within: top 5 results

### Feature: Known item keyword search by ISBN

term: `9780820330365`

results include: 4436334 (top 5)

### Feature: Known item keyword search by ISSN

term: `0003-4843` or term: `00034843`

results include: 717714

### Feature: Keyword search by person author (natural order)

term: `Janneken Smucker`

results include: 11530547, 9612653, & 6601584

within: top 20 results

### Feature: Keyword search by person author (inverted order)

term: `Smucker, Janneken`

results include: 11530547, 9612653, & 6601584

within: top 20 results

### Feature: Keyword search by corporate author

term: `Beachy Amish Mennonite Fellowship`

results include: 8275414

### Feature: Keyword search by conference author

term: `Conference on Mennonite Cultural Problems`

results include: 1971319

### Feature: Keyword search by author (vernacular)

term: `周启鸣`

results include:13849669

### Feature: Subject keyword search (fuller, no quotes)

term: `Black nationalism--United States`

results include: 18676837 & 4436334 & 21840821

### Feature: Subject keyword search (fuller, quotes)

term: `"Black nationalism--United States"`

results include: 22351863, 1769212

### Feature: Subject keyword search (partial)

term: `Black nationalism`

results include:18676837 & 4436334 & 21840821

## Title Search
_Search box at the top of page with Title selected_

`?search_field=title&q=`

### Feature: Title search by title

term: `Amish Quilts`

results include: 11530547 & 11332882
    
### Feature: Title search by series title (no quotes)

term: `Black studies & critical thinking`

results include: 22861017, 22861022, & 9486620

### Feature: Title Search: Alternate title

term: `Running on Empty`

results include: 15194655 

within: note, this will fall pretty far back in the search results, which is fine 

### Feature: Title Search: Former title

term: `Office equipment salesman` 

results include: `117623`

### Feature: Title Search: Related Title

term: `Convention on the Rights of the Child (1989 November 20). 1995`

results include: 1993082    

term: `Geology of the Pietersburg area`

results include: 1438897

## Author Search

_Search box at the top of page with Author/Creator selected_

`?search_field=author&q=`

### Feature: Author search by person author (natural order)

term: `Janneken Smucker`

results include: catkeys: 11530547, 9612653, & 6601584

within: top 20 results

### Feature: Author search by person author (inverted order)

term: `Smucker, Janneken`

results include: 1530547, 9612653, & 6601584 

within: top 20 results

### Feature: Author search by corporate author

term: `Beachy Amish Mennonite Fellowship`

results include: 8275414

within: note, this may fall farther back in the search results, which is fine 

### Feature: Author search by conference author

term: `Conference on Mennonite Cultural Problems`

results include: 1971319

### Feature: Keyword search by author (vernacular)

term: `周启鸣`

results include: 13849669

within: top 20 results

## Subject Search
_Search box at the top of page with Subject selected_

`?search_field=subject&q=`

### Feature: Subject search (fuller, no quotes)

term: `Black nationalism--United States`

results include: 18676837 & 4436334 & 21840821

### Feature: Subject search (fuller, quotes)

term: `"Black nationalism--United States"`

results include: 22351863, 1769212

### Feature: Subject search (basic/partial)

term: `Black nationalism`

results include: 18676837 & 4436334 & 21840821

# Advanced Search

Advanced search includes both one-term specialized searches and then some combos of multiple terms.

## Single Term Searches

### Feature: Series: Series title

field: series

term: `Black studies & critical thinking`

results include: 22861023 & 22861022

### Feature: Series: Series keyword

field: series

term: `critical thinking`

results include: 22861023 & 22861022

within: note, these may fall pretty far back in the search results, which is fine 

### Feature: ISBN search

field: identifiers

term: `9780820330365`
     
results include: 4436334 

### Feature: ISSN Search

field: identifiers

term: `0003-4843` or `00034843`

results include: 717714

### Feature: Publisher Search

field: publisher

term: `Peter Lang`

results include: 4660904, 1742952, 23794738 

within: note, these may fall pretty far back in the search results, which is fine 

### Feature: Publication Date Search (single)

field: range[pub_date_itsi][begin]=

term: 2022

results include: 38337883

within: somewhere (note, if this is too much of a problem, including it in combination terms might do better)

### Feature: Publication Date Search (range)

field/term: range%5Bpub_date_itsi%5D%5Bbegin%5D=2022&range%5Bpub_date_itsi%5D%5Bend%5D=2023

results include: 38337883

within: somewhere (note, if this is too much of a problem, including it in combination terms might do better)

## Combination Searches

### Advanced Search for Tractatus in German

fields:

`title=logic*`
`author=Wittgenstein`
`f_inclusive%5Baccess_facet%5D%5B%5D=In+the+Library`
`f_inclusive%5Bformat%5D%5B%5D=Book`
`f_inclusive%5Blanguage_facet%5D%5B%5D=German`
`f_inclusive%5Blc_1letter_facet%5D%5B%5D=B+-+Philosophy%2C+Psychology%2C+Religion`

returns: 1215314

### Looking for Scholastic Books About Friendship, Published after 2000, in our Juvenile Collections!

`subject=friendship`
`publisher=Scholastic`
`f_inclusive%5Bformat%5D%5B%5D=Juvenile+Book`
`f_inclusive%5Blocation_facet%5D%5B%5D=Altoona+-+Juvenile+Literature+Collection&f_inclusive%5Blocation_facet%5D%5B%5D=Behrend+-+Juvenile+Literature+Collection&f_inclusive%5Blocation_facet%5D%5B%5D=Brandywine+-+Juvenile+Collection&f_inclusive%5Blocation_facet%5D%5B%5D=Education+%26+Behavioral+Sciences+Library%2C+501+Paterno+-+Juvenile&f_inclusive%5Blocation_facet%5D%5B%5D=Fayette+-+Juvenile+Literature+Collection&f_inclusive%5Blocation_facet%5D%5B%5D=Harrisburg+-+Juvenile+Literature+Collection+-+3rd+Floor&f_inclusive%5Blocation_facet%5D%5B%5D=Lehigh+Valley+-+Juvenile+Literature+Collection`
`range%5Bpub_date_itsi%5D%5Bbegin%5D=2000`

## Vernacular language/cjk

### Feature: Search in Simplified Chinese (title)

field: title

term: 广西壮族自治区地图

results include: 12348543

### Feature: Search in Traditional Chinese (title)

field: title

term: : 廣西壯族自治區地圖

results include: 12348543

# Other stuff

### Feature: Link to MARC view

When I am looking at a record page for an item with a MARC record, e.g. https://catalog.libraries.psu.edu/catalog/23794738  

https://catalog.libraries.psu.edu/catalog/23794738/marc_view should be linked on the page.
