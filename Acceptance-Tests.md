# Basic Search 

## Keyword searching

Search box at the top of page with Keyword selected

**Feature: Known item keyword search by title (basic)**
As a user  
When I enter an item's title into the basic search box (e.g. "Amish Quilts")  
Then the results I get should prioritize things with matching titles (11530547 & 11332882 )  
  
**Feature: Known item keyword search by series title**
As a user  
When I search for a series title (e.g. "Black studies & critical thinking")  
I should get results including books in that series (22861023 & 22861022)  

**Feature: Known item keyword search by catkey**
As a user  
When I search for a catkey  
Then the first result I get is that catkey. (e.g. 4436334)  

**Feature: Known item keyword search by ISBN**
As a user  
When I Keyword search for an ISBN (as 9780820330365 or 978-0820330365 or 978-0-8203-3036-5)  
Then I should find the book I'm looking for (4436334)   

**Feature: Known item keyword search by ISSN**
As a user  
When Keyword search for an ISSN (as 1460-3586 or 14603586)  
Then I should find what I'm looking for (23912499)  

**Feature: Keyword search by person author (natural order)**
As a user  
When I search for an author by name in natural order (e.g. Janneken Smucker)  
Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Keyword search by person author (inverted order)**
As a user  
When I search for an author by name in inverted order (e.g. Smucker, Janneken)  
Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Keyword search by corporate author**
As a user  
When I search for a corporate author (e.g. Beachy Amish Mennonite Fellowship)  
Then I want to find books by that group (e.g. 8275414)  

**Feature: Keyword search by conference author**
As a user  
When I search for a conference author (e.g. Conference on Mennonite Cultural Problems)  
Then I want to find books from that conference (1971319 & also ones with very similar name 1971332)  

**Feature: Keyword search by author (vernacular)**
As a user  
When I search for an author using their actual name, not Latinized translation (e.g. 周启鸣 )  
Then my results should be primarily their books (13849669)  

**Feature: Subject keyword search (fuller)**
As a user  
When I search for a longer subject heading like "Black nationalism--United States"   
Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 where it's a full subject heading AND 21840821 where it's only part of one of the subject headings)  
  
**Feature: Subject keyword search (partial)**
As a user  
When I search subject like "Black nationalism"  
Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 & 21840821)  

## Title Search
Search box at the top of page with Title selected.

**Feature: Title search by title**
As a user  
When I enter an item's title into the basic search box (e.g. "Amish Quilts")  
Then the results I get should prioritize things with matching titles (11530547 & 11332882 )  
  
**Feature: Title search by series title**
As a user  
When I search for a series title (e.g. "Black studies & critical thinking")  
I should get results including books in that series (22861023 & 22861022)  

## Author Search

Search box at the top of page with Author/Creator selected

**Feature: Author search by person author (natural order)**
As a user  
When I search for an author by name in natural order (e.g. Janneken Smucker)  
Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Author search by person author (inverted order)**
As a user  
When I search for an author by name in inverted order (e.g. Smucker, Janneken)  
Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Author search by corporate author**
As a user  
When I search for a corporate author (e.g. Beachy Amish Mennonite Fellowship)  
Then I want to find books by that group (e.g. 8275414)  

**Feature: Author search by conference author**
As a user  
When I search for a conference author (e.g. Conference on Mennonite Cultural Problems)  
Then I want to find books from that conference (1971319 & also ones with very similar name 1971332)  

**Feature: Author search by author (vernacular)**
As a user  
When I search for an author using their actual name, not Latinized translation (e.g. 周启鸣 )  
Then my results should be primarily their books (13849669)  

## Subject Search
Search box at the top of page with Author/Creator selected

**Feature: Subject search (fuller)**
As a user  
When I search for a longer subject heading like "Black nationalism--United States"   
Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 where it's a full subject heading AND 21840821 where it's only part of one of the subject headings)  
  
**Feature: Subject search (partial)**
As a user  
When I search subject like "Black nationalism"  
Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 & 21840821)  

# Advanced Search

**Feature: Title Search: Main title**
As a user  
When I use Title search for words in a main title (e.g. "Amish Quilts")  
Then the results I get should prioritize things with matching titles (11530547 & 11332882 )  

**Feature: Title Search: Series title**
As a user  
When I use Title search for a series title (e.g. "Black studies & critical thinking")  
I should get results including books in that series (22861023 & 22861022)  

**Feature: Title Search: Alternate title**
As a user  
When I use Title search for an alternate title (e.g. "Running on Empty")  
Then I should get results prioritizing things with matching titles and additional title titles (15194655)  

**Feature: Title Search: Former title**
As a user  
When I use Title search for a former title title (e.g. "Office equipment salesman")  
Then I should get results prioritizing things with matching titles and additional titles titles (117623)  

**Feature: Title Search: Related Title**
As a user  
When I use Title search for a related title (730), (e.g. "Convention on the Rights of the Child (1989 November 20). 1995")  
Then I should get a results prioritizing things which include that related title (1993082)   
When I use Title search for a related title (740), (e.g. "Geology of the Pietersburg area")  
Then I should get a result prioritizing things which include that related title (1438897)  

**Feature: Author Search: by person author (natural order)**
As a user  
When I use Author search using the author's name in natural order (e.g. Janneken Smucker)  
Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Author Search: by person author (inverted order)**
As a user  
When I use Author search using the author's name in inverted order (e.g. Smucker, Janneken)  
Then my results should be primarily their books (e.g. 11530547 & 9612653 & 6601584)  

**Feature: Author Search: by corporate author**
As a user  
When I use Author search to find a corporate author (e.g. Beachy Amish Mennonite Fellowship)  
Then I want to find books by that group (e.g. 8275414)  

**Feature: Author Search: by conference author**
As a user  
When I use Author search to find a a conference author (e.g. Conference on Mennonite Cultural Problems)  
Then I want to find books from that conference (1971319 & also ones with very similar name 1971332)  

**Feature: Author Search: by author (vernacular)**
As a user  
When I use Author search to find an author by their actual name, not Latinized translation (e.g. 周启鸣 )   
Then my results should be primarily their books (13849669)  

**Feature: Subject Search: (fuller)**
As a user  
When I search Subject for a longer subject heading like "Black nationalism--United States"   
Then I want to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 where it's a full subject heading AND 21840821 where it's only part of one of the subject headings)  

**Feature: Subject Search: (partial)**
As a user  
When I search subject like "Black nationalism"   
Then I want  to find the books for which that's a full or partial subject heading (e.g. 18676837 & 4436334 & 21840821)  

**Feature: Subject Search: (non-LC)**
As a user  
When I search a MeSH subject like "Respiratory Physiological Phenomena"  
Then I want to find books for which that's a full or partial subject heading (e.g. 6428819)  

**Feature: Subject Search: (children's)**
As a user  
When I search a children's subject like "Growth -- Fiction"  
Then I want to be able to find books where that's a children's subject heading (2047570)  

**Feature: Series: Series title**
As a user  
When I use Series search for a series title (e.g. "Black studies & critical thinking")  
I should get results including books in that series (22861023 & 22861022)  

**Feature: Series: Series keyword**
As a user  
When I use Series search for keywords in a series title (e.g. "critical thinking")  
I should get results including books in that series (22861023 & 22861022) -- note, there may be other series which show up for this and make it higher up the list.  

**Feature: ISBN search**
As a user  
When I ISBN/ISSN search for an ISBN (as 9780820330365 or 978-0820330365 or 978-0-8203-3036-5)  
Then I should find the book I'm looking for (4436334)  

**Feature: ISSN Search**
As a user  
When I ISBN/ISSN search for an ISSN (as 1460-3586 or 14603586)  
Then I should find what I'm looking for (23912499)  

**Feature: Publisher Search**
As a user  
When I use Publisher search (Peter Lang)  
Then I should get results which are only things published by that entity (23794738)  

**Feature: Publication Date Search (single)**
As a user
When I put a year in publication date search  
Then I should see results of publications with a date (from the leader) matching that year or including that year  

**Feature: Publication Date Search (range)**
As a user  
When I put a year in publication date search  
Then I should see results of publications with a date (from the leader) which falls within those years  


# Vernacular language/cjk

**Feature: Search in Chinese (title)**
As a user  
If I search in Chinese for an item with a Chinese title  
Then I should get the item and the Chinese should display correctly  

(we need more of these and more specific)  

# Other stuff

**Feature: Link to MARC view**
As a user  
When I am looking at a record page for an item with a MARC record  
Then I should be able to click a link and see the MARC  