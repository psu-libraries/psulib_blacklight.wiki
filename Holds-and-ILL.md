# Replicating Hold Function

This currently documents how the Hold function should work in order to replicate current behaviors. We will extend this after initial release.

## I Want It Button Logic

Display for I Want It button should follow the following logic:

* IF the WebServices response contains `holdable` == true
* AND (whichever logical choice we decide [in this issue](https://github.com/psu-libraries/psulib_blacklight/issues/522))

then display the "I Want It" button on both homepage and record page Holdings and Availability view.

## Hold Screen Display

Hold screen should do the following:

* If single item (see below) allow user to select pickup location and date no longer wanted.
* If multiple items (see below) allow user to select which items are wanted as well as pickup location & date no longer wanted.
* Confirm details.
* Allow user to return to whatever they were doing or otherwise stay in the same ecosystem. (decision point: WHAT page do we load when it completes? how to they get back where they were? just use back button? Do we load their My Account when the hold has been placed?)

## Determining Single and Multiple Volumes

If a record has many copies of a single volume, the hold placement screen should simply have you select pickup and date needed by. A single volume may be determined by identical call numbers on a bibliographic record (possibly across many CallInfo records in the WebServices response).

If a record has multiple volumes (whether one or many copies), the hold placement screen should display a checkbox for each unique call number value. It should only allow you to select items for which a hold can be successfully placed (see Missing, Lost, and Other UnHoldable Items).

* Example of many copies of single volume: [Amish Quilt](https://catalog.libraries.psu.edu/catalog/483630)
* Example of several copies of multiple volumes + missing copy: [Alien Quadrilogy](https://catalog.libraries.psu.edu/catalog/2890523)

## Missing, Lost, and Other UnHoldable Items

Some items attached to a "holdable" record may not be put on hold. This may occur when copies are missing, when copies are in reference, when they're on course reserve, etc. If the record has multiple copies of a single volume, _this is not an issue_ if at least **one copy** is holdable. This should be something we can determine by checking holdable status at the TitleInfo level of the response.

On items with multiple volumes and call numbers, we will need to check that at least one item of each call number is available before displaying the checkbox to put that item on hold. This should be determined by consulting the currentLocationID and homeLocationIDs:

* If an item's homeLocationID and currentLocationID are [holdable locations](https://cat.libraries.psu.edu/uhtbin/Lists/locations), it should be displayed as a possible selection.
* If neither or only one is a holdable location, it should not be displayed as a possible selection.
* If a unique call number is in two locations, one of which is holdable and one of which is not is not, per logic above (e.g. one copy is in Reference at Berks and one is in General Stacks at Harrisburg), it should be allowed to be put on hold.

See sample data for missing, etc. items.



Earlier drafts referenced currentLocationID, however the homeLocationID seems to be of primary import when placing holds. It is possible that while currentLocationID is not important for "I Want It" display, it remains important here. This should be reviewed.

# Long-Term Goal: No Recalls

We should evaluate how difficult this would be to achieve and determine whether it should be done in the initial release or later on.

If the item is holdable, display an "I Want It" button which uses logic defined during the "I Want It" conversations with Access Services to either:

* Put a hold on available items
* If not a PA borrower (or other excluded type), send to Illiad along with basic fields for the record.
* If a PA borrower (or other excluded type) put a non-recalling hold on items which are checked out

If user is not logged in, prompt login. If eligible for Illiad but doesn't yet have account, use PSU's auth system to populate a form to create the account.

## Putting a hold on available items

If there are multiple call number records attached to a bib record, the user should have a chance to use check boxes to select which items they want to put on hold. Example catkey: c135532.

If some items are checked out, see next section for behavior.

## Additional Info and Exceptions

There will be times where some items are not currently available and others are. In that case, on the page where one selects holds should not display check boxes for those items but instead include a link to ILL. Right now, these links are displayed on the initial item display but not on the checkbox page after clicking I Want It. Example catkey: c50643

## Active Holds/My Account

For display of active holds (and eventually ILL) see [required components of the My Account page](https://github.com/psu-libraries/psulib_blacklight/wiki/My-Account-Components).

# Sample Data for Missing and Lost Books

When a book is LOST, LOST-CLAIM, LOST-ASSUM, or LOST-PAID, it simply doesn't show up in the WebServices response. What we have to worry about is probably putting holds on MISSING books or on books of which one volume-type is on ILL/ILL-only/otherwise unavailable.

## Response with Missing Item

When an item is missing but there are other things on the record, it remains holdable. Therefore we will probably need to test the `currentLocationID` when displaying items which can be put on hold.

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>746470</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>2</totalCopiesAvailable>
            <libraryWithAvailableCopies>Penn State Harrisburg</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Annex (UP)</libraryWithAvailableCopies>
            <totalResvCopiesAvailable>0</totalResvCopiesAvailable>
            <locationOfFirstAvailableItem>MARSHALL</locationOfFirstAvailableItem>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>332.024R631t</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>746470-2001</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>MISSING</currentLocationID>
                <homeLocationID>STACKS-HB3</homeLocationID>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HG179.R6 1953</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000063412727</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>MARSHALL</currentLocationID>
                <homeLocationID>MARSHALL</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>UP-ANNEX</libraryID>
            <classificationID>DEWEY</classificationID>
            <callNumber>332.024R631t</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000006151133</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>CATO-PARK</currentLocationID>
                <homeLocationID>CATO-PARK</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <numberOfBoundwithLinks>0</numberOfBoundwithLinks>
    </TitleInfo>
</LookupTitleInfoResponse>
```

## Response with ILL Item and On Hold Item

This title has one volume checked out to ILL. Attempts to put this on hold will fail. One volume is currently being held for someone else. That's fine, it can be put on hold. It'll just go in the queue. The third volume is 

If these were all the same item, there would be no problem, but since they're separate volumes, only those in some locations can be put on hold. What should our tests be to see whether there's one or more volumes?

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>21330963</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>1</totalCopiesAvailable>
            <libraryWithAvailableCopies>Penn State Berks</libraryWithAvailableCopies>
            <totalResvCopiesAvailable>0</totalResvCopiesAvailable>
            <locationOfFirstAvailableItem>STACKS-BK</locationOfFirstAvailableItem>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>BERKS</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV7911.F589A3 2014 v.1</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000079963404</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>ILL</currentLocationID>
                <homeLocationID>STACKS-BK</homeLocationID>
                <dueDate>2020-03-30T00:00:00.345-04:00</dueDate>
                <chargeable>false</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>BERKS</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV7911.F589A3 2014 v.2</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000079959056</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>STACKS-BK</currentLocationID>
                <homeLocationID>STACKS-BK</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>BERKS</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV7911.F589A3 2014 v.3</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000079957878</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>ONHOLD-PA</currentLocationID>
                <homeLocationID>STACKS-BK</homeLocationID>
                <chargeable>true</chargeable>
                <numberOfHolds>1</numberOfHolds>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <numberOfBoundwithLinks>0</numberOfBoundwithLinks>
    </TitleInfo>
</LookupTitleInfoResponse>
```

## Response with Reference and Not-Reference Copies

In theory each volume should be requestable because one copy is available and we don't have to tell people where it's coming from. What happens if we send a request to the reference copy? What response do we get? We shouldn't be able to put these on hold.

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>8160141</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>10</totalCopiesAvailable>
            <libraryWithAvailableCopies>Penn State Beaver</libraryWithAvailableCopies>
            <libraryWithAvailableCopies>Penn State Harrisburg</libraryWithAvailableCopies>
            <totalResvCopiesAvailable>0</totalResvCopiesAvailable>
            <locationOfFirstAvailableItem>REF-BR</locationOfFirstAvailableItem>
            <holdable>true</holdable>
            <bookable>false</bookable>
        </TitleAvailabilityInfo>
        <CallInfo>
            <libraryID>BEAVER</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV6779.S63 2012 v.1</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074690374</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>REF-BR</currentLocationID>
                <homeLocationID>REF-BR</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>BEAVER</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV6779.S63 2012 v.2</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074690381</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>REF-BR</currentLocationID>
                <homeLocationID>REF-BR</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>BEAVER</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV6779.S63 2012 v.3</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074690398</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>REF-BR</currentLocationID>
                <homeLocationID>REF-BR</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>BEAVER</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV6779.S63 2012 v.4</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074690404</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>REF-BR</currentLocationID>
                <homeLocationID>REF-BR</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>BEAVER</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV6779.S63 2012 v.5</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074690343</itemID>
                <itemTypeID>REF-ITEM</itemTypeID>
                <currentLocationID>REF-BR</currentLocationID>
                <homeLocationID>REF-BR</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV6779.S63 2012 v.1</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074173167</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>STACKS-HB3</currentLocationID>
                <homeLocationID>STACKS-HB3</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV6779.S63 2012 v.2</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074207756</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>STACKS-HB3</currentLocationID>
                <homeLocationID>STACKS-HB3</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV6779.S63 2012 v.3</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074207749</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>STACKS-HB3</currentLocationID>
                <homeLocationID>STACKS-HB3</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV6779.S63 2012 v.4</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074207732</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>STACKS-HB3</currentLocationID>
                <homeLocationID>STACKS-HB3</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <CallInfo>
            <libraryID>HARRISBURG</libraryID>
            <classificationID>LC</classificationID>
            <callNumber>HV6779.S63 2012 v.5</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000074207725</itemID>
                <itemTypeID>BOOKFLOAT</itemTypeID>
                <currentLocationID>STACKS-HB3</currentLocationID>
                <homeLocationID>STACKS-HB3</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
            </ItemInfo>
        </CallInfo>
        <numberOfBoundwithLinks>0</numberOfBoundwithLinks>
    </TitleInfo>
</LookupTitleInfoResponse>
```

## Response with LOST-type item

This is a sample response for a record with a lost-type item and a replacement item. Only the replacement item is returned. I have several others -- this one is intended to demonstrate the response.

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<LookupTitleInfoResponse xmlns="http://schemas.sirsidynix.com/symws/standard">
    <TitleInfo>
        <titleID>885188</titleID>
        <TitleAvailabilityInfo>
            <totalCopiesAvailable>1</totalCopiesAvailable>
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
            <callNumber>DT390.G2L46 1965</callNumber>
            <numberOfCopies>1</numberOfCopies>
            <ItemInfo>
                <itemID>000081151516</itemID>
                <itemTypeID>BOOK</itemTypeID>
                <currentLocationID>PATTEE-1</currentLocationID>
                <homeLocationID>PATTEE-1</homeLocationID>
                <chargeable>true</chargeable>
                <fixedTimeBooking>false</fixedTimeBooking>
                <staffNote>{Replacement for item# 000005705559}</staffNote>
            </ItemInfo>
        </CallInfo>
        <numberOfBoundwithLinks>0</numberOfBoundwithLinks>
    </TitleInfo>
</LookupTitleInfoResponse>
```