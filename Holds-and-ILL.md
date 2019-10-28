# Replicating Hold Function

Display for I Want It button should continue to follow current rules. Hold screen should do the following:

* If single item (see below) allow user to select pickup location and date no longer wanted.
* If multiple items (see below) allow user to select which items are wanted as well as pickup location & date no longer wanted.
* Confirm details.
* Allow user to return to whatever they were doing or otherwise stay in the same ecosystem.

## Determining Single and Multiple Items

* Example of many copies of single item: [Amish Quilt](https://catalog.libraries.psu.edu/catalog/483630)
* Example of several copies of multiple-itme: [Alien Quadrilogy](https://catalog.libraries.psu.edu/catalog/2890523)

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