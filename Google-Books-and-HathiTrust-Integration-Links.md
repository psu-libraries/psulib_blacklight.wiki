## Integrating HathiTrust ETAS Links

To:

- improve load time,
- remove JavaScript,
- and include items with HathiTrust Emergency Temporary Access Service links in the Access: Online search and facet,

we will be directly indexing data from the HathiTrust overlap report. See separate documentation on [synthesizing overlap data](https://github.com/psu-libraries/psulib_blacklight/wiki/Synthesizing-overlap-data-from-HathiTrust) which includes links to how others have done similar work. Initial implementation will treat items with `access: allow` and `access: deny` (in the HathiTrust overlap report) the same. See [splitting ETAS and public domain below for more info](https://github.com/psu-libraries/psulib_blacklight/wiki/Google-Books-and-HathiTrust-Integration-Links#enhancement-splitting-hathitrust-etas-and-public-domain).

### Indexing

Our final CSV pairs OCLC number and `htid`, `ht_bib_key` and `access` to be indexed.

| field | data |
| --- | --- |
| access_facet | Online |
| hathitrust_struct | {ht_id, access} for mono <br>  {ht_bib_key, access} for multi/serial |

### Initial Display

- Use `ht_id` to generate links to the resource using the following structure: `https://hdl.handle.net/2027/<ht_id>?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu`
- In search result view, display box with HathiTrust logo and link with text `Check out digital copy through HathiTrust`
- In item view, use same display as search result view with additional text: `By special arrangement in response to the COVID-19 pandemic, patrons may access this resource online through the HathiTrust Emergency Temporary Access Service.`

### Enhancement: Splitting HathiTrust ETAS and Public Domain

Besides items temporarily available through the ETAS program, HathiTrust contains many public domain works. These do not require the user to check them out or otherwise be affiliated with Penn State. In the interest of clarity and extending usability, we should simply direct users straight to these items, rather.

To get this data, we use the column for access in overlap file. Access contains the following values: allow, deny, or is blank.

- `Allow` - the item has always been open.
- `Deny` - the item is normally restricted. Items whose access is Deny are what has become available via ETAS.
- `Blank` - the record doesn't have a match in HathiTrust.

Hathi items are indexed with access values `allow` and `deny` filtering out the `blank` ones, to distinguish items only available through ETAS and items which are always available. 

#### Curbside Pickup Change of Logic for Public Domain

##### For Multi/Serial Records:

During ETAS-only, we had prioritized public domain status when creating hathi links (if `allow` AND `deny`, then `allow`). Now that we are implementing curbside pickup, we need to reverse this logic (if `allow` AND `deny`, then `deny`) as we are using deny/etas status to suppress the "I Want It" button. If an item's status is _only_ `allow`, we will continue to treat it as public domain.

This will need to be reverted if we a) completely close the libraries again, b) switch to the post-ETAS public domain vs. search inside practice.

##### For Mono Records:

We will keep prioritizing public domain status when creating hathi links (if `allow` AND `deny`, then `allow`).

##### For records that contain both Mono and Multi/Serial

If there's a mix of access levels, use `allow` which will direct a patron to the catalog view. 

#### Display for Public Domain Items
 
- Mono records: Link to the item using the url: https://hdl.handle.net/2027/`ht_id` where `ht_id` of an object which is always open.
- Multi/Serial records: Link to the item using the url: https://catalog.hathitrust.org/Record/`ht_bib_key`.
- Link text in search results should be changed to: `Access digital copy through HathiTrust`
- Link text in item page should be changed to: `Access digital copy through HathiTrust` and explainer text removed.

#### Display for ETAS

Display for ETAS items will not change.

### Enhancement: Different Links for Mono and Multi/Serial Items

Our initial implementation links directly to the checkout page (or public domain view) for individual items. While this is the most efficient way to get patrons to the item they need when a single (mono) item exists, it does not support multi-volume and serials records well. The user will need to backtrack to the catalog record to view all volumes and may become confused.

Therefore, the next enhancement involves indexing IDs and generating links dependant on the item type as well as the access type. We can do this by using `htid` for records which are only `item_type`: `mono` and `ht_bib_key` for records which are `item_type`: `multi` or `item_type`: `serial`. In cases where the same OCLC # has both a row with `mono` and a row with either `multi` or `serial`, we will use the `multi/serial` option.

- If item is mono: index the `htid` to an appropriate field (based on access) and send users directly to the checkout page or scan view.
- If the item is multi or serial: index the `ht_bib_key` to an a appropriate field (based on access) and send the user to the catalog record. The link syntax to send the user to the catalog record is: `https://catalog.hathitrust.org/Record/<ht_bib_key>?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu`. Once ETAS ends, we can remove `?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu`.

### Post ETAS Considerations

After the ETAS program ends, we may want to continue the process with two minor alterations:

1. When indexing data, any rows only with access: "deny" should no longer add **any** value to access_facet.
2. Remove ETAS explainer text and change the link text as `Search inside at HathiTrust` to indicate that one can search inside the item at HathiTrust.
3. Remove `?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu` from the urls.

## HathiTrust Bib API Integration Documentation

Documentation on how to integrate HathiTrust using their [bibliographic API](https://www.hathitrust.org/bib_api).

### Classic CAT

In the classic CAT we used the simple, single-identifier brief API request.

`http://catalog.hathitrust.org/api/volumes/brief/<id type>/<id value>.json` where
- `<id type>` is 'oclc'
- `<id vaule>` is the OCLC number.  
  
<br>

The JSON data structure returned is detailed in the documentation.
- If one item is returned and `usRightsString` matches `Full view`, link is `{itemUrl}` with link text `Full View`
- If one item is returned but doesn't match `Full view`, link is `{itemUrl}?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu` with link text `Temporary Access`.

  _Note: The appending of `?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu` is for the Emergency Temporary Access (ETAS) service. When the ETAS is over, the link for `Temporary Access` will be `https:\/\/catalog.hathitrust.org\/Record\/{fromRecord}` and link text `Temporary Access` will revert back to `Limited Access`._

- If more than one item is returned, link is `https:\/\/catalog.hathitrust.org\/Record\/{fromRecord}?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu` with link text `View multiple volumes`. 

  _Note: The appending of `?urlappend=%3Bsignon=swle:urn:mace:incommon:psu.edu` is for the (ETAS) service. When the ETAS is over this is removed._

<br>

HathiTrust logo: https://www.hathitrust.org/documents/hathitrust_logos.eps

## Google Books Integration Documentation

