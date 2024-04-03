## Symphony vs. ILL Request Functions

## HathiTrust Links

HathiTrust links should only be included when the materials are out of copyright and usable. HathiTrust's "search inside" does not include the same snippet option as Google Books and only tells you which pages contain a word. This is not useful to the vast majority of patrons seeking to learn more about the materials. 

sample record: 871019

## Google Books API

## Browse Search

Browse search basic assumptions:

* Browse button appears on any record with an LC or Dewey Call #
* Browse search list is one continuous list (e.g. if you start at two points 10 call #s apart, you should see the same 10 calls between them in both lists)
* Paging between them should result in the next call #s in order without overlap. One exception: Because of how we treat "You're Looking For" as a list item when there is no exact match to a search term, there is an overlap if you page backward and then forward again. That's known and acceptable.
* When there are multiple volumes or call #s on a record, any volume info should not display. Multiple call #s should generate a dropdown. However, volume info should still be sorted properly in list (see example below where v.25 and v.26 are on the same record).

### Number of Results Expands and Contracts Smoothly

Default # of results is 20. The results list should smoothly expand to 50 results (same as paging forward) and contract down to 10.

### LC Browse Is A Continuous List

Search for these in separate tabs:

* HD31.J5974 2017 (we should have quite a few editions of this by year)
* HD31.J815 1995 

These should return different segments of one continuous list. It should be easy to visually compare the two. This pairing is based on the previous sharding issue. If we are getting issues, that's the most likely culprit.

### Volume Ordering in Browse

Are the volumes of a multi-record series such as "Methods in molecular biology" showing up correctly? This particular series was a problem before we solved the issue of browsing sharding.

* Call #: QH506.M45
* Starting volume catkey: 1903866

### Multiple Volumes or Call Numbers on One Record

Using search above, on the second page of results (by 20s), we should see:

* _Computer analysis of sequence data_ (1597589) - which does not display a call # because volumes 25 & 26 are on the same record.
* _Chromosome analysis protocol_ (1723935) - which has two different call #s and should display appropriately in the listing (as the correct call # with a dropdown) and in the record.

### Dewey Browse

Suggested search: 745.1. A **lot** of our Dewey call numbers are not the kind you might see in the public library and may not have any periods in them. Example: 747G41a - which is not an error on our part.

## Archival Materials Request Links

## Scan Links

_This document is up-to-date as of 2024-04. It attempts to make use of things which won't be reloaded/removed, but the organic nature of our catalog means that it may have to be updated._