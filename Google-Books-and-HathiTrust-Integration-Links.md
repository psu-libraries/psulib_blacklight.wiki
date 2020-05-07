## HathiTrust Integration Documentation

Here is the documentation on how to integrate HathiTrust using their API.

https://www.hathitrust.org/bib_api

In the classic CAT we used the simple, single-identifier brief API request.

`http://catalog.hathitrust.org/api/volumes/brief/<id type>/<id value>.json`

where the the `<id type>` was oclc and `<id vaule>` we used was the OCLC number.

`http://catalog.hathitrust.org/api/volumes/brief/oclc/<oclc number>.json`

The JSON data structure returned is detailed in the documentation.

If the one item is returned,  
If the "usRightsString" matches "Full view" we link to `itemUrl`


## Google Books Integration Documentation

