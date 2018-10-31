For each record, the catalog should display a list of its attached items with their locations, call numbers, and availabilities. This may be collapsed on the search results page.

This data an be obtained using Sirsi's Web Services. Using the catkey returns an XML response which can then be parsed for display. 

# Display / Functionality

The display should provide the user with the following information, generally:

- Do we have available copies of the item/items?
- Where are they located?
- How can the user easily get to them?
- (How) can the user put them on hold (especially since they'll often be at other libraries)?

Possible: break down item location by library. Display in box per library which contains a link to that library's information/hours. This may involve grouping multiple CallInfo records which belong to the same library but contain different call #s.

Question: Do we have enough information to link to floor maps?

# Web Services Field Definitions

Broken down by response section to identify the critical fields for displaying availability. [This is a first draft and we may need to document more items for display or behind-the-scenes logic.]

## TitleInfo

The first section, with overall information about what can be done with it.

* `TitleAvailabilityInfo/totalCopiesAvailable` - test whether == 0 or > 0 to determine whether we say the item is available.
* `TitleAvailabilityInfo/holdable` - test whether "true" or "false" to determine behavior of request/hold.
* `TitleAvailabilityInfo/bookable` - (determine exactly what this means -- just equipment and rooms? If so, are we displaying these?)

## CallInfo

Each of these entries is for a single call number in a single library. It may have more than one item under it, depending on how many copies of that particular call number are available in that library. We may need to parse this in a way that groups libraries together, then groups call numbers.

* `libraryID` - the ID of the library in which the record is located. Uses Libraries data.
* `callNumber` - the call number of the item or set of items.
* `numberOfCopies` - number of copies.

## ItemInfo

Inside CallInfo, one per actual item. So if we have multiple copies of a thing which has one call # and the copies are at the same library, they'll be listed separately here with their ItemID and location information.

* `ItemID` - may be needed in order determine if a thing is on course reserve or for other back-end processing
* `currentLocationID` - where the item currently is. Uses Locations data.
* `homeLocationID` - where the item belongs if it's checked out. Uses Locations data.
* `chargeable` - true/false. whether item can be checked out?