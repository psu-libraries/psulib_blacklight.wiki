# Basic Search 

## Keyword searching

Search box at the top of page with Keyword selected

**Feature: Known item keyword search by title (basic)**

When I keyword search for a record's title: `Amish Quilts`

Then the results I get should prioritize things with matching titles, catkeys: 11530547 & 11332882
  
**Feature: Known item keyword search by series title**

When I keyword search for a series title: `Black studies & critical thinking`

I should get results including books in that series, including catkeys: 22861017, 22861022, & 9486620

**Feature: Known item keyword search by catkey**

When I keyword search for a catkey: `4436334`

Then the one of the top results I get should be that catkey: 4436334

**Feature: Known item keyword search by ISBN**

When I keyword search for an ISBN: `9780820330365`

Then I should find the book I'm looking for: 4436334

**Feature: Known item keyword search by ISSN**

When I keyword search for an ISSN: `0003-4843` or `00034843`

Then I should find what I'm looking for, catkey: 717714

Note: due to the fluid nature of the catalog, in many cases we can't come up with the exact results we expect. Instead, these results spell out catkeys which we expect to be returned in the search results. If they should be among top results, that's specified. Most will happen to be among top results, but their ranking might look different in 5 years of collecting/weeding. These may need to be periodically audited.

# Basic Search

## Keyword searching

_Search box at the top of page with Keyword selected_ aka `?search_field=all_fields&q=`

**Feature: Known item keyword search by title (basic)**

When I keyword search for a record's title: `Amish Quilts`

Then the results I get should prioritize things with matching titles, catkeys: 11530547 & 11332882
  
**Feature: Known item keyword search by series title**

When I keyword search for a series title: `Black studies & critical thinking`

I should get results including books in that series, including catkeys: 22861017, 22861022, & 9486620

**Feature: Known item keyword search by catkey**

When I keyword search for a catkey: `4436334`

Then the one of the top results I get should be that catkey: 4436334

**Feature: Known item keyword search by ISBN**

When I keyword search for an ISBN: `9780820330365`

Then I should find the book I'm looking for: 4436334

**Feature: Known item keyword search by ISSN**

When I keyword search for an ISSN: `0003-4843` or `00034843`

Then I should find what I'm looking for, catkey: 717714

**Feature: Keyword search by person author (natural order)**

When I keyword search for an author by name in natural order: `Janneken Smucker`

Then the first page of my results should include their books, catkeys: 11530547, 9612653, & 6601584

**Feature: Keyword search by person author (inverted order)**

When I keyword search for an author by name in inverted order: `Smucker, Janneken`

Then the first page of my results should include their books, catkeys: 11530547, 9612653, & 6601584 

**Feature: Keyword search by corporate author**

When I search for a corporate author: `Beachy Amish Mennonite Fellowship`

Then my results should include their works, catkey: 8275414  (note that they are also in titles and subjects, so it's fine that this result isn't the first one)

**Feature: Keyword search by conference author**

When I search for a conference author: `Conference on Mennonite Cultural Problems`

Then I want to find books from that conference, catkey: 1971319

**Feature: Keyword search by author (vernacular)**

When I search for an author using their actual name, not Latinized translation: `周启鸣`

Then my results should include their works, catkey: 13849669

**Feature: Subject keyword search (fuller, no quotes)**

When I search for a longer subject heading like: `Black nationalism--United States`

Then I my results should include works for which that's a full or partial subject heading, catkeys: 18676837 & 4436334 & 21840821

**Feature: Subject keyword search (fuller, quotes)**

When I search for a longer subject heading like: `Black nationalism--United States`

Then my results should include works for which that's a full subject heading, catkeys: 22351863, 1769212

**Feature: Subject keyword search (partial)**

When I keyword search for a base subject like: `Black nationalism`

Then my results should include works for which that's a full or partial subject heading, catkeys: 18676837 & 4436334 & 21840821

## Title Search
_Search box at the top of page with Title selected_ `?search_field=title&q=`

**Feature: Title search by title**

When I title search for a record's title: `Amish Quilts`

Then the results I get should prioritize things with matching titles, catkeys: 11530547 & 11332882
    
**Feature: Title search by series title (no quotes)**

When I title search for a series title: `Black studies & critical thinking`

I should get results including books in that series, including catkeys: 22861017, 22861022, & 9486620

## Author Search

_Search box at the top of page with Author/Creator selected_ `?search_field=author&q=`

**Feature: Author search by person author (natural order)**

When I author search for an author by name in natural order: `Janneken Smucker`

Then the first page of my results should include their books, catkeys: 11530547, 9612653, & 6601584

**Feature: Author search by person author (inverted order)**

When Iauthor search for an author by name in inverted order: `Smucker, Janneken`

Then the first page of my results should include their books, catkeys: 11530547, 9612653, & 6601584 

**Feature: Author search by corporate author**

When I author for a corporate author: `Beachy Amish Mennonite Fellowship`

Then my results should include their works, catkey: 8275414  (note that they are also in titles and subjects, so it's fine that this result isn't the first one)

**Feature: Author search by conference author**

When I author search for a conference author: `Conference on Mennonite Cultural Problems`

Then my results should include proceedings from that conference, catkey: 1971319

**Feature: Keyword search by author (vernacular)**

When I author search for an author using their actual name, not Latinized translation: `周启鸣`

Then my results should include their works, catkey: 13849669

## Subject Search
Search box at the top of page with Author/Creator selected

**Feature: Subject search (fuller)**

    When I search for a longer subject heading like "Black nationalism--United States"   
    Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 where it's a full subject heading AND 21840821 where it's only part of one of the subject headings)  
  
**Feature: Subject search (partial)**

    When I search subject like "Black nationalism"  
    Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 & 21840821)  

# Advanced Search

**Feature: Title Search: Main title**

    When I use Title search for words in a main title (e.g. "Amish Quilts")  
    Then the results I get should prioritize things with matching titles (11530547 & 11332882 )  

**Feature: Title Search: Series title**

    When I use Title search for a series title (e.g. "Black studies & critical thinking")  
    I should get results including books in that series (22861023 & 22861022)  

**Feature: Title Search: Alternate title**

    When I use Title search for an alternate title (e.g. "Running on Empty")  
    Then I should get results prioritizing things with matching titles and additional title titles (15194655)  

**Feature: Title Search: Former title**

    When I use Title search for a former title title (e.g. "Office equipment salesman")  
    Then I should get results prioritizing things with matching titles and additional titles titles (117623)  

**Feature: Title Search: Related Title**

    When I use Title search for a related title (730), (e.g. "Convention on the Rights of the Child (1989 November 20). 1995")  
    Then I should get a results prioritizing things which include that related title (1993082)   
    
    When I use Title search for a related title (740), (e.g. "Geology of the Pietersburg area")  
    Then I should get a result prioritizing things which include that related title (1438897)  

**Feature: Author Search: by person author (natural order)**

    When I use Author search using the author's name in natural order (e.g. Janneken Smucker)  
    Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Author Search: by person author (inverted order)**

    When I use Author search using the author's name in inverted order (e.g. Smucker, Janneken)  
    Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Author Search: by corporate author**

    When I use Author search to find a corporate author (e.g. Beachy Amish Mennonite Fellowship)  
    Then I want to find books by that group (e.g. 8275414)  

**Feature: Author Search: by conference author**

    When I use Author search to find a a conference author (e.g. Conference on Mennonite Cultural Problems)  
    Then I want to find books from that conference (1971319 & also ones with very similar name 1971332)  

**Feature: Author Search: by author (vernacular)**

    When I use Author search to find an author by their actual name, not Latinized translation (e.g. 周启鸣 )   
    Then my results should be primarily their books (13849669)  

**Feature: Subject Search: (fuller)**

    When I search Subject for a longer subject heading like "Black nationalism--United States"   
    Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 where it's a full subject heading AND 21840821 where it's only part of one of the subject headings)  

**Feature: Subject Search: (partial)**

    When I search subject like "Black nationalism"   
    Then I want  to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 & 21840821)  

**Feature: Subject Search: (non-LC)**

    When I search a MeSH subject like "Respiratory Physiological Phenomena"  
    Then I want to find books for which that's a full or partial subject heading (e.g. 6428819)  

**Feature: Subject Search: (children's)**

    When I search a children's subject like "Growth -- Fiction"  
    Then I want to be able to find books where that's a children's subject heading (2047570)  

**Feature: Series: Series title**

    When I use Series search for a series title (e.g. "Black studies & critical thinking")  
    I should get results including books in that series (22861023 & 22861022)  

**Feature: Series: Series keyword**

    When I use Series search for keywords in a series title (e.g. "critical thinking")  
    I should get results including books in that series (22861023 & 22861022) -- note, there may be other series which show up for this and make it higher up the list.  

**Feature: ISBN search**

    When I ISBN/ISSN search for an ISBN (as 9780820330365 or 978-0820330365 or 978-0-8203-3036-5)  
    Then I should find the book I'm looking for (4436334)  

**Feature: ISSN Search**

    When I ISBN/ISSN search for an ISSN (as 1460-3586 or 14603586)  
    Then I should find what I'm looking for (23912499)  

**Feature: Publisher Search**

    When I use Publisher search (Peter Lang)  
    Then I should get results which are only things published by that entity (23794738)  

**Feature: Publication Date Search (single)**

    When I put a year in publication date search  
    Then I should see results of publications with a date (from the leader) matching that year or including that year  

**Feature: Publication Date Search (range)**

    When I put a year in publication date search  
    Then I should see results of publications with a date (from the leader) which falls within those years  


# Vernacular language/cjk

**Feature: Search in Chinese (title)**

    If I search in Chinese for an item with a Chinese title  
    Then I should get the item and the Chinese should display correctly  

(we need more of these and more specific)  

# Other stuff

**Feature: Link to MARC view**

    When I am looking at a record page for an item with a MARC record  
    Then I should be able to click a link and see the MARC  


**Feature: Subject keyword search (fuller, no quotes)**

When I search for a longer subject heading like: `Black nationalism--United States`

Then I my results should include works for which that's a full or partial subject heading, catkeys: 18676837 & 4436334 & 21840821

**Feature: Subject keyword search (fuller, quotes)**

When I search for a longer subject heading like: `Black nationalism--United States`

Then I my results should include works for which that's a full subject heading, catkeys: 22351863, 1769212

**Feature: Subject keyword search (partial)**

When I search subject like "Black nationalism" 

Then I want to find the books for which that's a full or partial subject heading, catkeys: 18676837 & 4436334 & 21840821

## Title Search
Search box at the top of page with Title selected.

**Feature: Title search by title**

    When I enter an item's title into the basic search box (e.g. "Amish Quilts")  
    Then the results I get should prioritize things with matching titles (11530547 & 11332882 )  
  
**Feature: Title search by series title**

    When I search for a series title (e.g. "Black studies & critical thinking")  
    I should get results including books in that series (22861023 & 22861022)  

## Author Search

Search box at the top of page with Author/Creator selected

**Feature: Author search by person author (natural order)**

    When I search for an author by name in natural order (e.g. Janneken Smucker)  
    Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Author search by person author (inverted order)**

    When I search for an author by name in inverted order (e.g. Smucker, Janneken)  
    Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Author search by corporate author**

    When I search for a corporate author (e.g. Beachy Amish Mennonite Fellowship)  
    Then I want to find books by that group (e.g. 8275414)  

**Feature: Author search by conference author**

    When I search for a conference author (e.g. Conference on Mennonite Cultural Problems)  
    Then I want to find books from that conference (1971319 & also ones with very similar name 1971332)  

**Feature: Author search by author (vernacular)**

    When I search for an author using their actual name, not Latinized translation (e.g. 周启鸣 )  
    Then my results should be primarily their books (13849669)  

## Subject Search
Search box at the top of page with Author/Creator selected

**Feature: Subject search (fuller)**

    When I search for a longer subject heading like "Black nationalism--United States"   
    Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 where it's a full subject heading AND 21840821 where it's only part of one of the subject headings)  
  
**Feature: Subject search (partial)**

    When I search subject like "Black nationalism"  
    Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 & 21840821)  

# Advanced Search

**Feature: Title Search: Main title**

    When I use Title search for words in a main title (e.g. "Amish Quilts")  
    Then the results I get should prioritize things with matching titles (11530547 & 11332882 )  

**Feature: Title Search: Series title**

    When I use Title search for a series title (e.g. "Black studies & critical thinking")  
    I should get results including books in that series (22861023 & 22861022)  

**Feature: Title Search: Alternate title**

    When I use Title search for an alternate title (e.g. "Running on Empty")  
    Then I should get results prioritizing things with matching titles and additional title titles (15194655)  

**Feature: Title Search: Former title**

    When I use Title search for a former title title (e.g. "Office equipment salesman")  
    Then I should get results prioritizing things with matching titles and additional titles titles (117623)  

**Feature: Title Search: Related Title**

    When I use Title search for a related title (730), (e.g. "Convention on the Rights of the Child (1989 November 20). 1995")  
    Then I should get a results prioritizing things which include that related title (1993082)   
    
    When I use Title search for a related title (740), (e.g. "Geology of the Pietersburg area")  
    Then I should get a result prioritizing things which include that related title (1438897)  

**Feature: Author Search: by person author (natural order)**

    When I use Author search using the author's name in natural order (e.g. Janneken Smucker)  
    Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Author Search: by person author (inverted order)**

    When I use Author search using the author's name in inverted order (e.g. Smucker, Janneken)  
    Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Author Search: by corporate author**

    When I use Author search to find a corporate author (e.g. Beachy Amish Mennonite Fellowship)  
    Then I want to find books by that group (e.g. 8275414)  

**Feature: Author Search: by conference author**

    When I use Author search to find a a conference author (e.g. Conference on Mennonite Cultural Problems)  
    Then I want to find books from that conference (1971319 & also ones with very similar name 1971332)  

**Feature: Author Search: by author (vernacular)**

    When I use Author search to find an author by their actual name, not Latinized translation (e.g. 周启鸣 )   
    Then my results should be primarily their books (13849669)  

**Feature: Subject Search: (fuller)**

    When I search Subject for a longer subject heading like "Black nationalism--United States"   
    Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 where it's a full subject heading AND 21840821 where it's only part of one of the subject headings)  

**Feature: Subject Search: (partial)**

    When I search subject like "Black nationalism"   
    Then I want  to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 & 21840821)  

**Feature: Subject Search: (non-LC)**

    When I search a MeSH subject like "Respiratory Physiological Phenomena"  
    Then I want to find books for which that's a full or partial subject heading (e.g. 6428819)  

**Feature: Subject Search: (children's)**

    When I search a children's subject like "Growth -- Fiction"  
    Then I want to be able to find books where that's a children's subject heading (2047570)  

**Feature: Series: Series title**

    When I use Series search for a series title (e.g. "Black studies & critical thinking")  
    I should get results including books in that series (22861023 & 22861022)  

**Feature: Series: Series keyword**

    When I use Series search for keywords in a series title (e.g. "critical thinking")  
    I should get results including books in that series (22861023 & 22861022) -- note, there may be other series which show up for this and make it higher up the list.  

**Feature: ISBN search**

    When I ISBN/ISSN search for an ISBN (as 9780820330365 or 978-0820330365 or 978-0-8203-3036-5)  
    Then I should find the book I'm looking for (4436334)  

**Feature: ISSN Search**

    When I ISBN/ISSN search for an ISSN (as 1460-3586 or 14603586)  
    Then I should find what I'm looking for (23912499)  

**Feature: Publisher Search**

    When I use Publisher search (Peter Lang)  
    Then I should get results which are only things published by that entity (23794738)  

**Feature: Publication Date Search (single)**

    When I put a year in publication date search  
    Then I should see results of publications with a date (from the leader) matching that year or including that year  

**Feature: Publication Date Search (range)**

    When I put a year in publication date search  
    Then I should see results of publications with a date (from the leader) which falls within those years  


# Vernacular language/cjk

**Feature: Search in Chinese (title)**

    If I search in Chinese for an item with a Chinese title  
    Then I should get the item and the Chinese should display correctly  

(we need more of these and more specific)  

# Other stuff

**Feature: Link to MARC view**

    When I am looking at a record page for an item with a MARC record  
    Then I should be able to click a link and see the MARC  
