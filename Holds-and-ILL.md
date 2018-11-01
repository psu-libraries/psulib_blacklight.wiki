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