## HathiTrust Integration Documentation

Here is the documentation on how to integrate HathiTrust using their API.

https://www.hathitrust.org/bib_api

In the classic CAT we used the simple, single-identifier brief API request.

`http://catalog.hathitrust.org/api/volumes/brief/<id type>/<id value>.json`

where the `<id type>` is oclc and `<id vaule>` is the OCLC number.

`http://catalog.hathitrust.org/api/volumes/brief/oclc/<oclc number>.json`

The JSON data structure returned is detailed in the documentation.

If one item is returned,  
If the `usRightsString` matches "Full view" then our link is `itemUrl`  
Else our link is `itemUrl`?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu`


## Google Books Integration Documentation

