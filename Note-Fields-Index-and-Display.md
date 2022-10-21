MARC records may contain several notes from a wide variety of optional note fields. For example, books in special collections are more likely to be "Bound With" than books elsewhere (see [Bound With details](https://github.com/psu-libraries/psulib_blacklight/wiki/Bound-With-in-Linked-Notes)). Archival materials are most likely to have "Biographical Note." Penn State's (and others') dissertations should have the "Dissertation Note," etc.

These notes are primarily intended for display purposes, to convey more information about the item or record to the end user.

Common/important notes are: `505` (Table of Contents) and `520` (Abstract). We will want to prioritize these notes and index the 505 in keyword search.

## Note Fields

In this table, the description comes from the label for that particular form.

| MARC field | Label |
| --- | ---|
| 5003a:5903a | Note |
| 501a | With |
| 502abcdgo | Dissertation Note |
| 504ab | Bibliography Note |
| 505agrt | Contents |
| 506abcdefu | Restrictions on Access |
| 507ab | Scale Note for Graphic Material |
| 508a | Creation/Production Credits Note |
| 510\| \*\|3abcux | Citation/References Note |
| 510\|0\*\|3abcux:510\|1\*\|3abcux | Indexed By |
| 510\|2\*\|3abcux | Selectively Indexed By |
| 510\|3\*\|3abcux:510\|4\*\|3abcux | Reviewed/Cited In |
| 511a | Participant/Performer Note |
| 513ab | Type of Report and Period Covered Note |
| 515a | Special Numbering |
| 516a | Type of File/Data |
| 518adop3 | Data/Place of Event |
| 520ab | Summary |
| 521\| \*\|3ab:521\|8\*\|3ab:521\|3\*\|3ab:521\|4\*\|3ab | Audience Note |
| 521\|0\*\|3ab | Reading Grade |
| 521\|1\*\|3ab | Interest Age |
| 521\|2\*\|3ab | Interest Grade |
| 522a | Geographic Coverage |
| 5243a | Preferred Citation |
| 525a | Supplement Note |
| 530abc3 | Other Forms |
| 533abcdefmn3 | Reproduction Note |
| 534pabcefklmnotxz3 | Original Version |
| 535\|1\*\|3abcdg | Location of Originals |
| 535\|2\*\|3abcdg | Location of Duplicates |
| 536abcdefgh | Funding Information |
| 538aiu3 | Technical Details |
| 540abcdu3 | Terms of Use and Reproduction |
| 541\| \*\|abcdefhn3:541\|1\*\|abcdefhn3 | Source of Acquisition |
| 542\| \*\|abcdefghijklmnopqrsu3:542\|1\*\|abcdefghijklmnopqrsu3 | Copyright Note |
| 544\|0\*\|abcden3 | Associated Materials |
| 544\|1\*\|abcden3:544\| \*\|abcden3 | Related Materials |
| 545\| \*\|abu:545\|1\*\|abu | Administrative History |
| 545\|0\*\|abu | Biographical Note |
| 546ab3 | Language Note |
| 547a | Title Varies |
| 550a | Issuing Body |
| 555\| \*\|abcd3:555\|8\*\|abcd3e | Index Note |
| 555\|0\*\|abcd3 | Finding Aid Note |
| 556az | Documentation Information |
| 561\| \*\|au3:561\|1\*\|au3 | Provenance |
| 562abcde3 | Version/Copy ID |
| 563au3 | Binding Information |
| 567ab | Methodology Note |
| 580a | Complexity Note |
| 583\| \*\|abcdefhijklnouz3:583\|1\*\|abcdefhijklnouz3 | Action Note |
| 585a3 | Exhibitions |
| 586a3 | Awards |
| 588a | Source of Description |
| 591a ([handled separately](https://github.com/psu-libraries/psulib_blacklight/wiki/Bound-With-in-Linked-Notes)!) | Bound With |
| 773\|0*\|abdghiklmnopqrstuwxyz34 | Part Of |
| 799a | Sub-Location |

## Note Fields Search

Currently, include 505 to keyword search.

## Note Fields Display

Most of these notes will be displayed near the bottom of the record. While there are a _lot_ of possible notes, few records will have more than 3-5 notes. Most will have fewer.
