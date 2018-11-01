# Documenting Current My Account

The *My Account* page allows users to view their checkouts, renew items, view and manage holds, and update their address in the system. In the current Cat, it does not engage at all with Illiad or Medianet but does display PALCI records since they have temporary records created in Sirsi Workflows. The account pages all include a message `** To ensure that your personal data is not seen by others, remember to close this window. **` along with a red Close button.

## Account Summary

Displays numbers for:

* items checked out
* holds available for pickup (under subheading Holds)
* outstanding holds (under subheading Holds)
* overdue items

Displays any kind of message about the account, e.g. that I owed $3 for returning a recalled book late.

Includes links to Checkouts/Renewals and Holds, despite these also being links in the page sub-sub header nav bar.

## Checkouts/Renewals

Displays summary of total items checked out at the top of the page. Displays number of items eligible for renewal and message about how to renew them on the page. Includes message about different people's eligibility for renewals and loan periods.

Displays a table of items checked out with the following data values:

* Title/Author (includes link to the book's catalog record)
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

* Title (includes link to record)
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

Selecting holds then has a complex process by which you can either tick a box to turn the Edit Select Holds button into a "Cancel Selected Holds" button _or_ you can change pickup location or not needed after date. Canceling holds includes dialog box to confirm.

## Update Address

When viewing this page, a link in the blue nav bar brings one to the Update Address page. This specifically updates one's patron record in Symphony.

# Required Features