Rather than rely on the Summon API as a second-hand method of searching the catalog, we need to directly integrate Blacklight search into the Libraries front page Bento search.

## Search

Use simple keyword search.

## Display Results

Display the following fields using the same layout as current Bento result. Fields labeled NEW below are new to Bento results:

* Title: (problem, we will want equivalent of `title_245ab_tsim` for which we do not have corresponding ssm.) Linked to catalog record.
* Author: `author_person_display_ssm` OR `author_corp_display_ssm` OR `author_meeting_display_ssm` (only one should exist. Consider using "if not exists" type logic to loop through above if we want to be 1000% sure.)
* Publication statement: `publication_display_ssm`
* **NEW**: `full_links_struct` if possible, do simple online access link to items which are online, saving the user a click
* **NEW/TEMPORARY**: Whatever we use for HathiTrust.
* Availability: using catkey and WebServices as before
* Format: `format` and appropriate icon (icons will need to be mapped to catalog formats vs. Summon formats, but we can reuse what's in Blacklight)

See `Box\Discovery Project\Blacklight Catalog\mockups` for `bento-digital-hathitrust.png` and `access-online-bento-blacklight-update.png` which are mockup display ideas. HathiTrust logo may need to be reduced to a square or removed entirely in order to streamline display. We will want simple display which quickly gets users to records.

## Errors

PR https://git.psu.edu/i-tech/ul/-/merge_requests/144 addresses updating the error message to link to Blacklight instead, which can be done right away anyway.