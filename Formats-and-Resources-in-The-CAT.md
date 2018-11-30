Current material formats according to Advanced Search:

- Archives & Manuscripts
- Audio Material
- Book
- Book, Juvenile
- Book, Reference
- Bound Journal
- Computer Disc, etc.
- Equipment
- File Folder
- Instructional Material
- Map
- Microfilm, Microfiche, etc.
- Multimedia Material
- Music Score
- Newspaper
- Online Resource
- Penn State Thesis (Bachelors)
- Penn State Thesis (Doctoral)
- Penn State Thesis (Masters)
- Reporter
- Statute
- Video Material

Desired materials formats (not finalized):

- Archives & Manuscripts
- Audio
- Book
- Juvenile Book
- Computer Disc, etc. (call this something else?)
- Equipment
- File Folder (???) [Get Rid of This]
- Instructional Material
- Journal
- Map
- Microfilm, Microfiche, etc.
- Multimedia Material
- Music Score
- Newspaper
- Online Resource
- Penn State Thesis (Bachelors) ??
- Penn State Thesis (Doctoral) ??
- Penn State Thesis (Masters) ??
- Reporter
- Statute
- Video

Process reflections...

2018-10-01: The above is currently managed within the item-type management, 949|t. In order to replicate the behavior above, we would have to index each 949|t as an array, use .uniq, and have multiple formats attached to the record. There are pros and cons here... it would better reflect all the things in the record. It would also sometimes cause issues when things like Electronic Resource which is also a Periodical...


2018-10-02: On reflection what could work would be getting the Type from the fixed field (008) and also getting the types from each 949|t. Make an array, .uniq it, then it would have, say "Periodical" and "Electronic resource" (or "Online resource"?), both of which are true. The former is more useful...


| Label | 949t codes | Resource Type or Media/Format Type |  |
| --- | --- | --- | --- |
| Instructional Material | INSTR-MATL | Resource type |  |
| Juvenile Book | JUVENILEBK  | Resource type |  |
| Book | BOOK, BOOKFLOAT, SERIAL, REF-ITEM    | Resource type |  |
| Journal/Periodical | BNDSER-HY, BNDSER-DSL, PERIODICAL, PERIODSPEC | Resource type |  |
| Microfilm, Microfiche, etc.  | MICROFORM | Media type |  |
| Newspaper | NEWSPAPER | Resource type |  |
| CD-ROM, DVD-ROM, etc. | E-MEDIA | Media Type |  |
| Archives & Manuscripts | ARCHIVES | Resource type |  |
| Audio | AUDIO  | Resource type |  |
| Equipment | LAPTOP, EQUIP4HR, EQUIP24HR, EQUIP3DAY, EQUIP5DAY, EQUIP7DAY, EQUIP14DAY, EQUIP24FEE | Resource type |  |
| Other | FOLDER | Resource type |  |
| Maps & Atlases | MAP, ATLAS, MAPSPEC  | Resource type |  |
| Multimedia Material   | MULTIMEDIA  | Resource type (we don't have anything better really) |  |
| Online Resource | ONLINE | Media type |  |
| Musical Score | SCORE, SCORESPEC | Resource type |  |
| Penn State Thesis (Doctoral) | THESIS-D | Resource type |  |
| Penn State Thesis (Bachelors) | THESIS-B | Resource type |  |
| Penn State Thesis (Masters) | THESIS-M | Resource type |  |
| Video | VIDEO | Resource type |  |
| Reporter | REPORTER | Reporter type |  |
| Statute | STATUTE | Resource type |  |

Here's an example from the Atlantic Monthly, which has Microform types, bound journals, reference items, etc. These are just a few.

```
.949.   |aMicrofilm|wASIS|c1|i470399-2001|d2/14/2001|lMICROS-BD|mBEHREND|rY|sY
|tMICROFORM|u4/12/2001
.949.   |aPO-98000302|wASIS|c1|iPO-98000302|d2/14/2001|lON-ORDER|mABINGTON|rY
|sY|tPERIODICAL|u4/12/2001
.949.   |aPeriodical|wASIS|c1|i470399-14001|d2/14/2001|lPERIOD-BD|mBEHREND|rY
|sY|tPERIODICAL|u4/12/2001
.949.   |aPeriodical|wASIS|c1|i470399-15001|d2/14/2001|lSTACKS-DE|mBRANDYWINE
|rY|sY|tPERIODICAL|u4/12/2001
.949.   |aPeriodical|wASIS|c1|i470399-22001|d2/14/2001|lSTACKS-FE|mFAYETTE|rY
|sY|tPERIODICAL|u4/12/2001
.949.   |aPeriodical|wASIS|c1|i470399-25001|d2/14/2001|lPERIOD-HB|mHARRISBURG
|rY|sY|tPERIODICAL|u4/12/2001
.949.   |aAP2.A8|wLCPER|c1|i470399-27001|d2/14/2001|lPERIOD-AH|mUP-ARTSHUM|rY
|sY|tPERIODICAL|u4/12/2001
.949.   |aAP2.A8 v.1-38 1857-76 index|wLCPER|c1|i000026981901|d2/14/2001
|lPATTEE-COL|mUP-SPECCOL|rY|sY|tPERIODICAL|u4/12/2001
.949.   |aMicro 3 LAC 30001-99|wASIS|c1|i470399-32001|d2/14/2001|lMICROS-HB
|mHARRISBURG|rY|sY|tREF-ITEM|u4/12/2001
.949.   |aMicrofiche|wASIS|c1|i470399-33001|d2/14/2001|lSTACKS-SL|mSCHUYLKILL
|rY|sY|tMICROFORM|u4/12/2001
.949.   |aMicrofiche|wASIS|c1|i470399-35001|d2/14/2001|lMICROS-HB|mHARRISBURG
|rY|sY|tREF-ITEM|u4/12/2001
.949.   |aPO-95012051|wASIS|c1|iPO-95012051|lON-ORDER|mWILKESBAR|rY|sY
|tPERIODICAL|u7/3/2001
.949.   |aPO-99060502|wASIS|c1|iPO-99060502|lON-ORDER|mUP-ARTSHUM|rY|sY
|tPERIODICAL|u7/3/2001
.949.   |aAP2.A8 v.24 no.144 1869|wLCPER|c1|i000044909161|lGAINES|mUP-SPECCOL
|rY|sY|tPERIODICAL|u10/15/2001
.949.   |aAP2.A8 v.288 2001|wLCPER|c1|i000048376631|d8/11/2004|e8/11/2004
|lPATTEE-B|mUP-PAT|n1|rY|sY|tPERIODICAL|u2/28/2002
```