Rather than rely on the Summon API as a second-hand method of searching the catalog, we need to directly integrate Blacklight search into the Libraries front page Bento search.

## Search

Use simple keyword search.

## Display Results

Display the following fields:

* Title: Same thing we use for the main title display in the catalog, `title_display_ssm`. Linking to catalog record.
* Author: The primary author, whether person or other kind.
* Publication statement: `publication_display_ssm`
* `full_links_struct` if possible, do simple online access link to items which are online, saving the user a click
* HathiTrust data if exists in index.
* Availability: using catkey and WebServices
* Format: `format` and appropriate icon
