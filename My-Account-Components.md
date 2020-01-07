This will require integration with Symphony's Web Services and PSU's auth.

# Required Views/Functions

These don't have to look/function exactly the same as current Cat account. Focus on reducing duplication and streamlining functions like renewing all. Data available through Web Services may restrict what we can offer.

At the bottom of main summary page + each page, include links to our major policies pages:

* [Borrowing privileges: information about loan periods, check out limits, and more](https://libraries.psu.edu/services/borrow-renew/borrowing-privileges)
* [Questions about your library account?](https://libraries.psu.edu/services/borrow-renew)
* [Information about library user privacy](https://libraries.psu.edu/services/about-lending-services/user-privacy)

Include persistent link to _Update Address_: https://cat.libraries.psu.edu/uhtbin/psu_change_address_form?password=xxxxx&user_id=xxxxx

## Summary Page

Numbers and links for:

* Total items checked out
   * Total items Overdue
* Total items on hold
  * Total items ready for pickup
* Fines (total owed in $)
* Alerts
  * Patron Standing for `DELINQUENT`, `BARRED`, `BLOCKED` and `COLLECTION`

## Items Checked Out/Renewals

* View list of items checked out 
  * Only `circRecordList{status} = ACTIVE` should be displayed
  * Checkouts table should include following columns:
    * If item can be renewed, checkbox.
    * Title / Author (includes link to record) and *volume*
    * Item type ([map](https://github.com/psu-libraries/psulib_blacklight/blob/master/app/javascript/availability/item_types.json))
    * Times Renewed
    * Due Date
      * If recalled, original and new due dates + "Recalled" are displayed
      * If time due is 11:59pm, do not display time. Otherwise display time. (times other than 11:59pm are edge cases, such as course reserves)
    * Status 
      * `Overdue`, `Claims Returned`
      * possibly add color highlights like Stanford?
    * You Owe
* Select and renew individual items (if renewals possible)
* Renew all items checked out (this may not work if the person has too many items out -- check with current policies)
* If the person has fines, a link to the fines page.

Note: If not all items can be renewed, display error message above success message

## Holds Management

* View holds which are currently available for pickup
* Cancel holds which are currently available for pickup
* View outstanding holds
* Edit outstanding holds (either or both: pickup location & date no longer needed)
* Cancel outstanding holds

### Holds Display fields

* Checkbox (to allow cancel or date/pickup update)
* Title/Author, *volume*, and format. Link title to record.
* Availability (only in holds not ready for pickup)
* Pickup at
* Expires
* Status (only in holds not ready for pickup)

## Bills

Display fields:

* Title/Author, *volume*, and format. Link title to record.
* Reason
* You owe
* Date billed

## Placing Holds

Performed in BlackCat interface. See: [Holds documentation](https://github.com/psu-libraries/psulib_blacklight/wiki/Holds-and-ILL)

## Update Address

Retain original form for now. Link from Account summary page. Document form's functions and update as later improvement. Note: because of security flaws, this should be done sooner rather than later after initial release.

# Eventual Features

* Use Illiad data to add ILLs to list of items checked out, even if this requires linking back to Illiad to manage them.

# Documenting CAT's My Account

(This area contains information about My Account in The CAT as we learn more nuances of current features. It should be consulted for information about how things currently work. It should be updated as we learn more. It is not the place to address how a current feature should be changed.)

The *My Account* page allows users to view their checkouts, renew items, view and manage holds, and update their address in the system. In the current Cat, it does not engage at all with Illiad or Medianet but does display PALCI records since they have temporary records created in Sirsi Workflows. The account pages all include a message `** To ensure that your personal data is not seen by others, remember to close this window. **` along with a red Close button. (note, we don't need to include this, this is just documentation of what we have now)

## Account Summary

Displays numbers for:

* items checked out
* holds available for pickup (under subheading Holds)
* outstanding holds (under subheading Holds)
* overdue items
* fines

Displays any kind of message about the account, e.g. that I owed $3 for returning a recalled book late.

Includes links to Checkouts/Renewals and Holds, despite these also being links in the page sub-sub header nav bar.

## Checkouts/Renewals

Displays summary of total items checked out at the top of the page. Displays number of items eligible for renewal and message about how to renew them on the page. Includes message about different people's eligibility for renewals and loan periods.

Displays a table of items checked out with the following data values:

* Title display field (includes link to the book's catalog record)
* Times renewed
* Due (if recalled, original and new due dates + "Recalled" are displayed)
* Status
* You owe

Actions:

* Select all
* Select individual items
* Button to "Renew Selected Items"

## Holds

Two sections, "Ready for Pickup" and "Outstanding Holds"

### Ready for Pickup

Ready for Pickup displays a table with the following fields:

* Title Display (includes link to record)
* Availability
* Pickup at
* Expires

Actions:

* Select all
* Select individual items
* Button to cancel selected holds

### Outstanding Holds

* Title (includes link to record)
* Availability (shows your position in queue)
* Pickup at
* Expires
* Status (e..g. Active)

Selecting holds then has a complex process by which you can either tick a box to turn the Edit Select Holds button into a "Cancel Selected Holds" button _or_ you can change pickup location or not needed after date. Canceling holds includes dialog box to confirm. Note issue with word "Cancel" to close without changing as well as to actually cancel hold.

## Update Address

This brings on currently to a page written in -- was it C?