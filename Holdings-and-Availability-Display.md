# Holdings and Availability

## Data Structure

The following is an outline of the sections of the XML response from The Cat and the data you can expect. See also Sample Data extracts at the bottom of the page.

### Title Availability Info

This section will be used to trigger information about whether there are available copies and whether copies can be put on hold.

Parent XML field: `TitleAvailabilityInfo` - occurs once

Important fields:

| field | min/max occurances | expectation | anticipated trigger | description |
| --- | --- | --- | --- | --- |
| `totalCopiesAvailable` | {1,1} | required | if 0, indicate that no copies are available | The number of ITEMS (including Online holdings) attached to a record **which are currently available**. It might be 800 different volumes of a serial publication. It might be 5 copies of the same item. It might have 0 copes available but we might have 20 items, all checked out. It might be 2 copies available but they're ON-ORDER. |
| `libraryWithAvailableCopies` | {0,many} | required <br>if `totalCopiesAvailable` > 0 | uncertain - possibly use to order display of holdings to ensure that libraries with available copies are shown first | One entry for each library which has at least one copy **available**. Contains name of the library. This can include Online, as "Online Resource" |
| `holdable` | {1,1} | required | hold dialogue/box/options | value: true/false. whether **any** copies of this can be put on hold (for example, it may _also_ include copies in Reference or Special Collections). |

### Call Info

Sirsi breaks down its holdings information by "Call Number" records. Each call number record is associated with:

1. a library
2. a call number
3. one or more items

If 5 copies of the same book are held at 5 different libraries, it will have 5 separate call number records. If a single library has volumes 1-5 of a series (or multi-volume work), it will have separate Call Info records for each of the separate call number. If two items are in the same library but in different shelving locations, this information will be on the Item Info subsection.

When using this data, we will want to group these together by library, then display info about call numbers by row.

Parent XML field: `CallInfo` - minimum one occurance.

| field | expectation | anticipated trigger | description |
| --- | --- | --- | --- |
| libraryID | required | use to group into libraries | An ID code for the library in which the item(s) from this call number are held, including ONLINE. |
| classificationID | required | unsure | describes the kind of classification used. Probably most important whether or not it's "LC" - Library of Congress or another system. |
| callNumber | required | use to display call number | if online, Call Number is "Electronic resource" |
| numberOfCopies | required | unsure | an integer of the number of items in this call number record. |

### Item Info

Parent XML field: `ItemInfo` - minimum one occurance? (bound withs?)

| field | expectation | anticipated trigger | description |
| --- | --- | --- | --- |
| homeLocationID | required | use to indicate where _in_ the library an item can be found | the ID of the region of the library in which it could be found assuming it's available, e.g. libraryID = UP-PAT and homeLocationID = PATERNO-4. |
| currentLocationID | required | unsure | including CHECKEDOUT, etc. |
| chargeable | required | use to display "Available" or "Not Available"? | values: true/false. Essentially whether a book is on hand or not. Reference books and others which require special handling are still chargeable->true. See example below for an item which is ON-ORDER but chargeable... |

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

It may require some logic, such as "Not Available" if chargeable == false. IF chargeable==true and homeLocationID != ON-ORDER (aquisitions, etc.?), then Available, else "Being Acquired by the Library"

### Hypothetical Groupings

1. Group Call Info records by libraryID.
2. Group Item Info by LocationID.
3. Display entries for each call number under its Location within a Library.

## Display on Search Results Page

At bottom of each record, a large button to expand to View Availability. Followed by a list of one library, 2 libraries, or say "Multiple Libraries." Do we get these library values from the faceting? Examples: Stanford's & Temple's. Temple includes colors for theirs. That might be advanced.

[Holdings Two Libraries](https://psu.app.box.com/file/412380755255)

[Holdings Multiple Libraries](https://psu.app.box.com/file/412408962637)

### Display Expanded Holdings on Search Results

When you expand the holdings/availability box in search results box, you will see items grouped by library..

Rules:

- Group by libraries
- For each library, display max 4 items, with either more or link to item page.
- In each library, display item call # paired with availability status.
  - If homeLocationIDs in a more than one location in a single library, break into separate parts? Make people click through?
  - example: what if we have a copy in Paterno stacks + a copy in Paterno leisure reading?
- Do we have a max number of libraries before we force viewing more? 

### Display of Online Items

An Online indicator and the URL to the item should be displayed above the Availability toggle. see search result for `Andrews' Diseases of the skin : clinical dermatology` https://searchworks.stanford.edu/catalog?utf8=%E2%9C%93&f%5Baccess_facet%5D%5B%5D=Online&search_field=search_title&q=+Andrews%27+Diseases+of+the+skin+%3A+clinical+dermatology

If an item is **only** available online, do not display the Availability Toggle. e.g. these search results: https://searchworks.stanford.edu/catalog?utf8=%E2%9C%93&f%5Baccess_facet%5D%5B%5D=Online&search_field=search_title&q=+Triennial+strategic+research+plan

## Display on Single Item Holdings Page

[note: Online goes at top of holdings? And/or elsewhere?]

Managing:

- Group by libraries
- In each library, display item call # paired with availability status.
  - If homeLocationIDs in a more than one location in a single library, break into separate parts? Make people click through?
  - example: what if we have a copy in Paterno stacks + a copy in Paterno leisure reading?

Whether we still limit number of items per library and then force expansion may depend on where we're putting the holdings info. Sidebar? Below item?

## Sample Data

## Single Item Sample Data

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
