# Availability

For Bound-Withs, see [Holdings and Availability for Bound-Withs](https://github.com/psu-libraries/psulib_blacklight/wiki/Holdings-and-Availability-for-Bound-Withs).

## Data Structure

The following is an outline of the sections of the XML availability response from the CAT and the data you can expect. 

### Title Info

TitleInfo contains:

| field | description | expectation | min/max occurrences |
| --- | --- | --- | --- |
| titleID | the catekey | always | {1,1} |
| CallInfo | Contains info for each unique call number/library pairing, nested to contain items to which it applies | always should have at least one if we have copies | {1,~} |
| numberOfBoundwithLinks | provides an integer of how many linked bound-with items are involved. 0 if none. | always occurs *if* we include parameter `&includeBoundTogether=true` | {1,1} |
| BoundwithLinkInfo | contains brief record info about things which are bound-with the titleid, including one entry for the title itself | if some/all items are bound with, then it will occur | {0,~} |

### Title Availability Info

This section will be used to trigger information about whether there are available copies and whether copies can be put on hold.

Parent XML field: `TitleAvailabilityInfo` - occurs once

| field | description | expectation | anticipated trigger | min/max occurrences | 
| --- | --- | --- | --- | --- |
| `totalCopiesAvailable` | The number of ITEMS (including Online holdings) attached to a record **which are currently available**. It might be 800 different volumes of a serial publication. It might be 5 copies of the same item. It might have 0 copes available but we might have 20 items, all checked out. It might be 2 copies available but they're ON-ORDER. | required | if 0, indicate that no copies are available | {1,1} |
| `libraryWithAvailableCopies` | One entry for each library which has at least one copy **available**. Contains name of the library. This can include Online, as "Online Resource" | required if `totalCopiesAvailable` > 0 | not using it for now| {0,many} |
| `holdable` | value: true/false. whether **any** copies of this can be put on hold (for example, it may _also_ include copies in Reference or Special Collections). | required | hold dialogue/box/options | {1,1} |

### Call Info

Sirsi breaks down its holdings information by "Call Number" records. Each call number record is associated with:

1. a library
2. a call number
3. one or more items

If 5 copies of the same book are held at 5 different libraries, it will have 5 separate call number records. If a single library has volumes 1-5 of a series (or multi-volume work), it will have separate Call Info records for each of the separate call number. If two items are in the same library but in different shelving locations, this information will be on the Item Info subsection.

When using this data, we will want to group these together by library, then display info about call numbers by row.

Parent XML field: `CallInfo` - minimum one occurrence.

| field | expectation | anticipated trigger | description |
| --- | --- | --- | --- |
| libraryID | required | use to group into libraries | An ID code for the library in which the item(s) from this call number are held, including ONLINE. |
| classificationID | required | we will not display this and at this time we won't act on it | describes the kind of classification used. Probably most important whether or not it's "LC" - Library of Congress or another system. |
| callNumber | required | use to display call number | if online, Call Number is "Electronic resource" (note - we will try to do other ways of displaying online and focus on links). |
| numberOfCopies | required | unsure | an integer of the number of items in this call number record. |

### Item Info

Parent XML field: `ItemInfo` - minimum one occurrence? (bound-withs?)

| field | expectation | anticipated trigger | description |
| --- | --- | --- | --- |
| homeLocationID | required | Currently not using. | the ID of the region of the library in which it could be found assuming it's available, e.g. libraryID = UP-PAT and homeLocationID = PATERNO-4.  |
| currentLocationID | required | Use to display where it currently is | including CHECKEDOUT, etc. |
| chargeable | required | Currently not using. | values: true/false. Essentially whether a book is on hand or not. Reference books and others which require special handling are still chargeable->true. See example below for an item which is ON-ORDER but chargeable... |
| itemTypeID | required | use to display an item type | [map exists in system](https://cat.libraries.psu.edu/uhtbin/Lists/item_types) |
| reserveCirculationRule | only if on course reserve | use to display information about the lending period for an item on course reserve | [map exists in system](https://cat.libraries.psu.edu/uhtbin/Lists/circrules) |
| dueDate | only exists if item is checked out. only **use** if reserveCirculationRule exists | use to display when a checked out item on course reserve is expected back | formatted with - 2019-12-19T00:00:00.550-05:00 (this is apparently 12:22pm?) |

**NOTE**: reserveCollectionID is used to provide the locationID of where the book is actually on reserve. It may be worth looking into whether this always matches the currentLocationID.

See [sample course reserve data](https://github.com/psu-libraries/psulib_blacklight/wiki/Holdings-and-Availability-Display#on-course-reserve-and-regular-shelf-sample-data) for sample data including due date.

Reserve rules and mappings:

```
RES-24HOUR: Reserve 24 hour loan
RES-24HRTE: Reserve 24 hour loan, no renewals, tech overdue fee, 24hr grace
RES-2HOUR: Reserve 2 hour loan
RES-2HRRNW: Reserve 2 hour loan w/ 1 renewal
RES-30MIN: Reserve 30 minute loan
RES-4HOUR: Reserve 4 hour loan
RES-5DAY: Reserve 5 day loan
RES-6HOUR: Reserve 6 hour loan
RES-7DAY: Reserve 7 day loan
RES-OVERNT: Reserve overnight loan
```

### Bound With Info

if `/numberOfBoundwithLinks` != 0, then check each for bound with in each entry field and display info about it below. We could also choose to check for `/BoundwithLinkInfo` exists.

## Display Fields

Display the values from the following XPaths in the following fields:

| Call Number | Material | Location |
| --- | --- | --- |
| `TitleInfo/CallInfo/callNumber` | `TitleInfo/CallInfo/ItemInfo/itemTypeID` | `TitleInfo/CallInfo/ItemInfo/currentLocationID` |

### Archived: Copy unavailable, request via Interlibrary Loan

_This process is now handled through the ['I Want It' button](https://github.com/psu-libraries/psulib_blacklight/wiki/Placing-Holds). The info in this section is for archive purposes only._

-  If the `currentLocationID` of an individual item is in the `request_via_ill` group below, display message `Copy unavailable, request via Interlibrary Loan` and link to Illiad.
   e.g. https://psu-illiad-oclc-org.ezaccess.libraries.psu.edu/illiad/upm/illiad.dll?Action=10&Form=30&isbn=&title=Physical%20review.%20A%2C%20General%20physics&aulast=American%20Physical%20Society.&callno=QC1.P42%20v.1%20p.1-538%201970&rfr_id=info%3Asid%2Fcat.libraries.psu.edu&date=1970-1989.

   where variables are:

   - title (title_245ab_tsim)
   - primary author (person/corporation/meeting)
   - isbn
   - date: from 264|\1|c or 264|\4|c
   - call number
   - where did you find this item cited (the new catalog URL)

- Do not display Call Number when `currentLocationID` is `ILLEND`.

```
  "request_via_ill": {
    "BINDERY": "This copy unavailable, submit request via Interlibrary Loan",
    "BINDPRP-DN": "Dickinson School of Law, Carlisle - Material in Bindery Prep",
    "DARCHIVE-P": "This copy unavailable, submit request via Interlibrary Loan",
    "DEPTCHARGE": "Material has been checked out to a department",
    "HARSHBARGR": "Interreligious Lib. 111 Pasquerilla Spiritual Ctr. Unavailable",
    "ILL": "On loan to another library",
    "ILLEND": "On loan to another library",
    "LOST": "This copy unavailable, submit request via Interlibrary Loan",
    "MISSING": "This copy unavailable, submit request via Interlibrary Loan",
    "REPAIR": "Material being repaired",
    "CANCELED": "Order Canceled; see order record for details."
  }
```

### Requestion Archival Materials Using Aeon

moved here: https://github.com/psu-libraries/psulib_blacklight/wiki/Requesting-Items-with-Aeon

### Request Digitization of Archival Thesis

moved here: https://github.com/psu-libraries/psulib_blacklight/wiki/Requesting-Items-with-Aeon

### Error Message when WebServices Not Available

If WebServices cannot be reached, the following error message should be displayed instead of Availability: "Please check back shortly for item availability or [ask a librarian](https://libraries.psu.edu/ask) for assistance." (this is the first draft of error message, review with team.)

## Display on Search Results Page
* At bottom of each record, a large button to expand to `View Availability`. 
* Followed by a list of one library, 2 libraries, or say "Multiple Libraries.". 
* If `totalCopiesAvailable` is 0, do not list any libraries next to availability button.

Examples: Stanford's & Temple's. 

* [Holdings Two Libraries](https://psu.app.box.com/file/412380755255)
* [Holdings Multiple Libraries](https://psu.app.box.com/file/412408962637)

### Display Expanded Holdings on Search Results

When you expand the Availability box in search results box, you see items grouped by library: 

- Group by libraries
- For each library, display max 4 items, with either more or link to item page.
- Do we have a max number of libraries before we force viewing more? 
* If homeLocationIDs in more than one location in a single library, break into separate parts. example: a copy in Paterno stacks + a copy in Paterno leisure reading

## Display on Single Item Holdings Page

Label: Availability

* Group by libraries
* For each library, display max 4 items, with a view more link.
* If homeLocationIDs in more than one location in a single library, break into separate parts. example: a copy in Paterno stacks + a copy in Paterno leisure reading

## Display of Online Items

* An Online indicator and the URL to the item should be displayed above the Availability toggle on the search results page (e.g. https://searchworks.stanford.edu/catalog?utf8=%E2%9C%93&f%5Baccess_facet%5D%5B%5D=Online&search_field=search_title&q=+Andrews%27+Diseases+of+the+skin+%3A+clinical+dermatology) and just above holdings on single item view. The online url is from the indexed `856` [URL fields](URL-Fields), not from the availability response.
* If an item is **only** available online, do not display the Availability Toggle. (e.g. https://searchworks.stanford.edu/catalog?utf8=%E2%9C%93&f%5Baccess_facet%5D%5B%5D=Online&search_field=search_title&q=+Triennial+strategic+research+plan)
* If an item has holdings both online and not online, then only display the availability for not online items in the availability section.

## Sample Data

### Single Item Sample Data

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
  <TitleInfo>
    <titleID>14085175</titleID>
    <TitleAvailabilityInfo>
      <totalCopiesAvailable>1</totalCopiesAvailable>
      <libraryWithAvailableCopies>Penn State Shenango</libraryWithAvailableCopies>
      <totalResvCopiesAvailable>0</totalResvCopiesAvailable>
      <locationOfFirstAvailableItem>MEDIA-SV</locationOfFirstAvailableItem>
      <holdable>true</holdable>
      <bookable>false</bookable>
    </TitleAvailabilityInfo>
      <CallInfo>
      <libraryID>SHENANGO</libraryID>
      <classificationID>LC</classificationID>
      <callNumber>PN1997.2.B6893 2015 DVD</callNumber>
      <numberOfCopies>1</numberOfCopies>
      <ItemInfo><itemID>000078025066</itemID>
      <itemTypeID>VIDEO</itemTypeID>
      <currentLocationID>MEDIA-SV</currentLocationID>
      <homeLocationID>MEDIA-SV</homeLocationID>
      <chargeable>true</chargeable>
      <fixedTimeBooking>false</fixedTimeBooking>
      </ItemInfo>
    </CallInfo>
  </TitleInfo>
</LookupTitleInfoResponse>
```

### Online-Only Sample Data

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>19508518</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>1</totalCopiesAvailable>
            <libraryWithAvailableCopies>Online Resource</libraryWithAvailableCopies>
            <totalResvCopiesAvailable>0</totalResvCopiesAvailable>
            <locationOfFirstAvailableItem>ONLINE</locationOfFirstAvailableItem>
            <holdable>false</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>ONLINE</libraryID>
            <classificationID>ASIS</classificationID>
            <callNumber>Electronic resource</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>19508518-1001</itemID>
                <itemTypeID>ONLINE</itemTypeID>
                <currentLocationID>ONLINE</currentLocationID>
                <homeLocationID>ONLINE</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{360 MARC}</staffNote>
            </ItemInfo>
        </CallInfo>
    </TitleInfo>
</LookupTitleInfoResponse>
```

### Multiple Libraries and Items Sample Data

```

<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>88730</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>863</totalCopiesAvailable>
            <libraryWithAvailableCopies>Penn State Erie</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Harrisburg</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Schuylkill</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Microforms Library (UP)</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Pattee Library and Paterno Library Stacks
                (UP)</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Annex (UP)</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Physical and Mathematical Sciences Library
                (UP)</libraryWithAvailableCopies>
            <totalResvCopiesAvailable>0</totalResvCopiesAvailable>
            <locationOfFirstAvailableItem>PERIOD-BD</locationOfFirstAvailableItem>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>BEHREND</libraryID>
            <classificationID>ASIS</classificationID>
            <callNumber>Microfilm</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>88730-12001</itemID>
                <itemTypeID>MICROFORM</itemTypeID>
                <currentLocationID>MICROS-BD</currentLocationID>
                <homeLocationID>MICROS-BD</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>BEHREND</libraryID>
            <classificationID>ASIS</classificationID>
            <callNumber>Periodical</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>88730-3001</itemID>
                <itemTypeID>PERIODICAL</itemTypeID>
                <currentLocationID>PERIOD-BD</currentLocationID>
                <homeLocationID>PERIOD-BD</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>ASIS</classificationID>
            <callNumber>Microfilm</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>88730-13001</itemID>
                <itemTypeID>MICROFORM</itemTypeID>
                <currentLocationID>MICROS-HB</currentLocationID>
                <homeLocationID>MICROS-HB</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>ASIS</classificationID>
            <callNumber>Periodical</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>88730-18001</itemID>
                <itemTypeID>PERIODICAL</itemTypeID>
                <currentLocationID>PERIOD-HB</currentLocationID>
                <homeLocationID>PERIOD-HB</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>SCHUYLKILL</libraryID>
            <classificationID>ASIS</classificationID>
            <callNumber>Periodical</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>88730-14001</itemID>
                <itemTypeID>PERIODICAL</itemTypeID>
                <currentLocationID>STACKS-SL</currentLocationID>
                <homeLocationID>STACKS-SL</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-MICRO</libraryID>
            <classificationID>LCPER</classificationID>
            <callNumber>Q1.N2</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>88730-1910001</itemID>
                <itemTypeID>MICROFORM</itemTypeID>
                <currentLocationID>MFICHE-NML</currentLocationID>
                <homeLocationID>MFICHE-NML</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LCPER</classificationID>
            <callNumber>Q1.N2 v.1 1869/70</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000047662810</itemID>
                <itemTypeID>PERIODICAL</itemTypeID>
                <currentLocationID>PATERNO-4</currentLocationID>
                <homeLocationID>PATERNO-4</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LCPER</classificationID>
            <callNumber>Q1.N2 v.2 1870</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000047662827</itemID>
                <itemTypeID>PERIODICAL</itemTypeID>
                <currentLocationID>PATERNO-4</currentLocationID>
                <homeLocationID>PATERNO-4</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Digitized Copy Instructions: Do not delete or replace the
                    ba...}</staffNote>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LCPER</classificationID>
            <callNumber>Q1.N2 v.3 1870/71</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000047662933</itemID>
                <itemTypeID>PERIODICAL</itemTypeID>
                <currentLocationID>PATERNO-4</currentLocationID>
                <homeLocationID>PATERNO-4</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Digitized Copy Instructions: Do not delete or replace the
                    ba...}</staffNote>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LCPER</classificationID>
            <callNumber>Q1.N2 v.4 1874</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000047662834</itemID>
                <itemTypeID>PERIODICAL</itemTypeID>
                <currentLocationID>PATERNO-4</currentLocationID>
                <homeLocationID>PATERNO-4</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Digitized Copy Instructions: Do not delete or replace the
                    ba...}</staffNote>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LCPER</classificationID>
            <callNumber>Q1.N2 v.5 1871/72</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000047662841</itemID>
                <itemTypeID>PERIODICAL</itemTypeID>
                <currentLocationID>PATERNO-4</currentLocationID>
                <homeLocationID>PATERNO-4</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Digitized Copy Instructions: Do not delete or replace the
                    ba...}</staffNote>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LCPER</classificationID>
            <callNumber>Q1.N2 v.6 1872</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000047662858</itemID>
                <itemTypeID>PERIODICAL</itemTypeID>
                <currentLocationID>PATERNO-4</currentLocationID>
                <homeLocationID>PATERNO-4</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Digitized Copy Instructions: Do not delete or replace the
                    ba...}</staffNote>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LCPER</classificationID>
            <callNumber>Q1.N2 v.7 1872/73</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000047662865</itemID>
                <itemTypeID>PERIODICAL</itemTypeID>
                <currentLocationID>PATERNO-4</currentLocationID>
                <homeLocationID>PATERNO-4</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
    </TitleInfo>
</LookupTitleInfoResponse>
```

### Checked Out Sample Data

(this item has been edited down to two copies available at different libraries and one checked out)

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>1947968</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>2</totalCopiesAvailable>
            <libraryWithAvailableCopies>Penn State Harrisburg</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State New Kensington</libraryWithAvailableCopies>
            <totalResvCopiesAvailable>0</totalResvCopiesAvailable>
            <locationOfFirstAvailableItem>STACKS-HB2</locationOfFirstAvailableItem>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>BF1548.V53 1993</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000026364131</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>STACKS-HB2</currentLocationID>
                <homeLocationID>STACKS-HB2</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>NEWKEN</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>BF1548.V53 1993</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000023436480</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>STACKS-NK</currentLocationID>
                <homeLocationID>STACKS-NK</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>BF1548.V53 1993</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000021618000</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>CHECKEDOUT</currentLocationID>
                <homeLocationID>PATERNO-2</homeLocationID>
                <dueDate>2019-08-13T00:00:00.974-04:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
    </TitleInfo>
</LookupTitleInfoResponse>
```

(same library, same item: one on shelf, one checked out)

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>1691712</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>1</totalCopiesAvailable>
            <libraryWithAvailableCopies>Penn State Abington</libraryWithAvailableCopies>
            <totalResvCopiesAvailable>0</totalResvCopiesAvailable>
            <locationOfFirstAvailableItem>CURRIC-AB</locationOfFirstAvailableItem>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>ABINGTON</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>D767.25.H6H4 1989</callNumber>
            <numberOfCopies>2</numberOfCopies>
            <ItemInfo>
                <itemID>000046767639</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>CURRIC-AB</currentLocationID>
                <homeLocationID>CURRIC-AB</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000059162667</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>CHECKEDOUT</currentLocationID>
                <homeLocationID>STACKS-BD</homeLocationID>
                <dueDate>2019-08-13T00:00:00.542-04:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
    </TitleInfo>
</LookupTitleInfoResponse>
```

### Course Reserve Sample Data

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>9131355</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>2</totalCopiesAvailable>
            <libraryWithAvailableCopies>Penn State Erie</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Wilkes-Barre</libraryWithAvailableCopies>
            <totalResvCopiesAvailable>2</totalResvCopiesAvailable>
            <libraryWithAvailableResvCopies>Penn State Abington</libraryWithAvailableResvCopies>
            <libraryWithAvailableResvCopies>Penn State Brandywine</libraryWithAvailableResvCopies>
            <locationOfFirstAvailableItem>STACKS-WS</locationOfFirstAvailableItem>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>ABINGTON</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>GN346.S86 2012</callNumber>
            <numberOfCopies>2</numberOfCopies>
            <ItemInfo>
                <itemID>000075221997</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>MISSING</currentLocationID>
                <homeLocationID>STACKS-AB</homeLocationID>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{GOBI}</staffNote>
            </ItemInfo>
            <ItemInfo>
                <itemID>000080300380</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>RESERVE-AB</currentLocationID>
                <homeLocationID>STACKS-FE</homeLocationID>
                <chargeable>true</chargeable>
                <reserveCollectionID>RESERVE-AB</reserveCollectionID>
                <reserveCirculationRule>RES-2HOUR</reserveCirculationRule>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>BEHREND</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>GN346.S86 2012</callNumber>
            <numberOfCopies>2</numberOfCopies>
            <ItemInfo>
                <itemID>000080334989</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>CHECKEDOUT</currentLocationID>
                <homeLocationID>STACKS-BD</homeLocationID>
                <dueDate>2019-12-19T00:00:00.842-05:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000078113480</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>STACKS-WS</currentLocationID>
                <homeLocationID>STACKS-WS</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>BRANDYWINE</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>GN346.S86 2012</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000078616066</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>RESERVE-WS</currentLocationID>
                <homeLocationID>STACKS-DE</homeLocationID>
                <chargeable>true</chargeable>
                <reserveCollectionID>RESERVE-WS</reserveCollectionID>
                <reserveCirculationRule>RES-2HOUR</reserveCirculationRule>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>WILKESBAR</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>GN346.S86 2012</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000078223486</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>REFRES-WB</currentLocationID>
                <homeLocationID>REFRES-WB</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>GN346.S86 2012</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000072646960</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>CHECKEDOUT</currentLocationID>
                <homeLocationID>PATERNO-2</homeLocationID>
                <dueDate>2019-11-12T12:22:00.842-05:00</dueDate>
                <chargeable>false</chargeable>
                <reserveCollectionID>RESERVE-PA</reserveCollectionID>
                <reserveCirculationRule>RES-2HRRNW</reserveCirculationRule>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{GOBI}</staffNote>
            </ItemInfo>
        </CallInfo>
        <numberOfBoundwithLinks>0</numberOfBoundwithLinks>
    </TitleInfo>
</LookupTitleInfoResponse>
```

### Multiple Items/Volumes, 1 Checked Out Sample Data

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>4357963</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>4</totalCopiesAvailable>
            <libraryWithAvailableCopies>Pattee Library and Paterno Library Stacks
                (UP)</libraryWithAvailableCopies>
            <totalResvCopiesAvailable>0</totalResvCopiesAvailable>
            <locationOfFirstAvailableItem>PATTEE-1</locationOfFirstAvailableItem>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>DS110.B394E93 2006 v.1</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000064123271</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>PATTEE-1</currentLocationID>
                <homeLocationID>PATTEE-1</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>DS110.B394E93 2006 v.2</callNumber>
            <numberOfCopies>2</numberOfCopies>
            <ItemInfo>
                <itemID>000063748451</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>PATTEE-1</currentLocationID>
                <homeLocationID>PATTEE-1</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000064123172</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>CHECKEDOUT</currentLocationID>
                <homeLocationID>PATTEE-1</homeLocationID>
                <dueDate>2019-08-13T00:00:00.953-04:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>DS110.B394E93 2006 v.3</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000077134455</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>PATTEE-1</currentLocationID>
                <homeLocationID>PATTEE-1</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>DS110.B394E93 v.4</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074612444</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>PATTEE-1</currentLocationID>
                <homeLocationID>PATTEE-1</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
    </TitleInfo>
</LookupTitleInfoResponse>
```

### On Course Reserve and Regular Shelf Sample Data

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>5716756</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>0</totalCopiesAvailable>
            <totalResvCopiesAvailable>1</totalResvCopiesAvailable>
            <libraryWithAvailableResvCopies>Pattee Library and Paterno Library Stacks
                (UP)</libraryWithAvailableResvCopies>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>BRANDYWINE</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>LB1025.3.H67 2010</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000067212781</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>CHECKEDOUT</currentLocationID>
                <homeLocationID>STACKS-HB3</homeLocationID>
                <dueDate>2019-08-13T00:00:00.939-04:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{GOBI}</staffNote>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>LB1025.3.H67 2010</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000067101498</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>RESERVE-PA</currentLocationID>
                <homeLocationID>PATERNO-3</homeLocationID>
                <chargeable>true</chargeable>
                <reserveCollectionID>RESERVE-PA</reserveCollectionID>
                <reserveCirculationRule>RES-2HRRNW</reserveCirculationRule>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
    </TitleInfo>
</LookupTitleInfoResponse>
```

### Mix of Checked Out and This Copy Is Not Available Please Request Via Inter-Library Loan

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>24053587</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>0</totalCopiesAvailable>
            <totalResvCopiesAvailable>0</totalResvCopiesAvailable>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>YORK</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>E909.O24A3 2018</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000080900825</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>ONHOLD-HY</currentLocationID>
                <homeLocationID>LEISURE-YK</homeLocationID>
                <chargeable>true</chargeable>
                <numberOfHolds>1</numberOfHolds>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{GOBI}</staffNote>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-PAT</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>E909.O24A3 2018</callNumber>
            <numberOfCopies>7</numberOfCopies>
            <ItemInfo>
                <itemID>000080787303</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>CHECKEDOUT</currentLocationID>
                <homeLocationID>LEISURE-PA</homeLocationID>
                <dueDate>2019-08-13T00:00:00.205-04:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Baker &amp; Taylor lease plan book}</staffNote>
            </ItemInfo>
            <ItemInfo>
                <itemID>000080787754</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>ILL</currentLocationID>
                <homeLocationID>LEISURE-PA</homeLocationID>
                <dueDate>2019-08-30T00:00:00.205-04:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Baker &amp; Taylor lease plan book}</staffNote>
            </ItemInfo>
            <ItemInfo>
                <itemID>000080787761</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>ILL</currentLocationID>
                <homeLocationID>LEISURE-PA</homeLocationID>
                <dueDate>2019-09-27T00:00:00.205-04:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Baker &amp; Taylor lease plan book}</staffNote>
            </ItemInfo>
            <ItemInfo>
                <itemID>000075744601</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>ILL</currentLocationID>
                <homeLocationID>LEISURE-PA</homeLocationID>
                <dueDate>2019-09-30T00:00:00.205-04:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Baker &amp; Taylor lease plan book}</staffNote>
            </ItemInfo>
            <ItemInfo>
                <itemID>000075744588</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>CHECKEDOUT</currentLocationID>
                <homeLocationID>LEISURE-PA</homeLocationID>
                <dueDate>2019-08-13T00:00:00.205-04:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Baker &amp; Taylor lease plan book}</staffNote>
            </ItemInfo>
        </CallInfo>
    </TitleInfo>
</LookupTitleInfoResponse>
```

### On-Order Sample Data

```
<CallInfo>
      <libraryID>ALTOONA</libraryID>
      <classificationID>LC</classificationID>
      <callNumber>AA15161097</callNumber>
      <numberOfCopies>1</numberOfCopies>
      <ItemInfo>
          <itemID>25363700-2001</itemID>
          <itemTypeID>BOOK</itemTypeID>
          <currentLocationID>ON-ORDER</currentLocationID>
          <homeLocationID>ON-ORDER</homeLocationID>
          <chargeable>true</chargeable>
          <numberOfHolds>3</numberOfHolds>
          <fixedTimeBooking>false</fixedTimeBooking>
          <staffNote>{GOBI}</staffNote>
      </ItemInfo>
  </CallInfo>
```

## In Transit Info

We've had a request from some circulation workers that we show what "In Transit" actually means. Right now, we just have the field currentLocationID = "INTRANSIT" which has no real content they can use. Students ask things like where it's going and when. We have system type information in the following fields:

| code | definition | sample value |
| --- | --- | --- |
| transitSourceLibraryID | library ID from which the item is coming | UP-PAT |
| transitDestinationLibraryID | library ID of destination library | ALTOONA |
| transitReason | values include: LIBRARY, HOLD | LIBRARY |
| transitDate | date/time it went in transit? | 2019-11-13T11:29:00.041-05:00 at 11:29am? |

We could use this to display something like:

**In Transit from Pattee and Paterno Libraries to Altoona (updated: 2019-11-13 11:29am)**

### Sample Data

```<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>28319046</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>23</totalCopiesAvailable>
            <libraryWithAvailableCopies>Penn State Abington</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Beaver</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Erie</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Berks</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Fayette</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Mont Alto</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State New Kensington</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Schuylkill</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Shenango</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Scranton</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State York</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Pattee Library and Paterno Library Stacks
                (UP)</libraryWithAvailableCopies>
            <totalResvCopiesAvailable>1</totalResvCopiesAvailable>
            <libraryWithAvailableResvCopies>Penn State Greater
                Allegheny</libraryWithAvailableResvCopies>
            <locationOfFirstAvailableItem>ON-ORDER</locationOfFirstAvailableItem>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>ALTOONA</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>BF76.7.P83 2020</callNumber>
            <numberOfCopies>4</numberOfCopies>
            <ItemInfo>
                <itemID>000073580942</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>STACKS-AA</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>ALTOONA</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T11:29:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000073581123</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>STACKS-AA</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>ALTOONA</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T11:30:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000073581215</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>STACKS-AA</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>ALTOONA</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T11:31:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000073581604</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>STACKS-AA</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>ALTOONA</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T11:28:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>BF76.7.P83 2020</callNumber>
            <numberOfCopies>7</numberOfCopies>
            <ItemInfo>
                <itemID>000081461493</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>REF-HB</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>HARRISBURG</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T10:11:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <numberOfHolds>1</numberOfHolds>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000081460618</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>REF-HB</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>HARRISBURG</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T10:13:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <numberOfHolds>1</numberOfHolds>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000081461509</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>REF-HB</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>HARRISBURG</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T10:14:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <numberOfHolds>1</numberOfHolds>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000081461516</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>REF-HB</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>HARRISBURG</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T10:15:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <numberOfHolds>1</numberOfHolds>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000081459445</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>REF-HB</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>HARRISBURG</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T10:16:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <numberOfHolds>1</numberOfHolds>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000081459452</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>REF-HB</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>HARRISBURG</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T10:17:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <numberOfHolds>1</numberOfHolds>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
            <ItemInfo>
                <itemID>000081249305</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>REF-HB</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>HARRISBURG</transitDestinationLibraryID>
                <transitReason>LIBRARY</transitReason>
                <transitDate>2019-11-13T10:18:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <numberOfHolds>1</numberOfHolds>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>SHENANGO</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>BF76.7.P83 2020</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000081463121</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>INTRANSIT</currentLocationID>
                <homeLocationID>RESERVE-SV</homeLocationID>
                <transitSourceLibraryID>UP-PAT</transitSourceLibraryID>
                <transitDestinationLibraryID>SHENANGO</transitDestinationLibraryID>
                <transitReason>HOLD</transitReason>
                <transitDate>2019-11-13T10:42:00.041-05:00</transitDate>
                <chargeable>true</chargeable>
                <numberOfHolds>1</numberOfHolds>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <numberOfBoundwithLinks>0</numberOfBoundwithLinks>
    </TitleInfo>
</LookupTitleInfoResponse>```