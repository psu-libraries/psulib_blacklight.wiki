## HathiTrust Integration Documentation

Here is the documentation on how to integrate HathiTrust using their [bibliographic API](https://www.hathitrust.org/bib_api).

### Classic CAT

In the classic CAT we used the simple, single-identifier brief API request.

`http://catalog.hathitrust.org/api/volumes/brief/<id type>/<id value>.json` where
- `<id type>` is 'oclc'
- `<id vaule>` is the OCLC number.  
  
<br>

The JSON data structure returned is detailed in the documentation.
- If one item is returned and `usRightsString` matches `Full view`, then the link is `{itemUrl}` with the link text `Full View`, otherwise (one item but doesn't match `Full view`) the link is `{itemUrl}?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu` with the link text `Temporary Access`.

  _Note: The appending of `?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu` is for the Emergency Temporary Access (ETAS) service. When the ETAS is over, the link for `Temporary Access` will be `https:\/\/catalog.hathitrust.org\/Record\/{fromRecord}` and link text `Temporary Access` will revert back to `Limited Access`._

- If more than one item is returned, then the link is `https:\/\/catalog.hathitrust.org\/Record\/{fromRecord}?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu` with the link text `View multiple volumes`. 

  _Note: The appending of `?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu` is for the (ETAS) service. When the ETAS is over this is removed._

<br>

HathiTrust logo: https://www.hathitrust.org/documents/hathitrust_logos.eps

## Google Books Integration Documentation

