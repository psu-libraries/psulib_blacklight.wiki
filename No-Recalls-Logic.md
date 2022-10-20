If the item has `holdable:true`, then we need to test:

1. Are all items checked out?
    - **yes:** trigger No Recalls
    - **no:** go to 2
2. Are items that are NOT checked out in **non-holdable** locations:
    - **yes:** trigger No Recalls
    - **no:** allow normal hold placement through Symphony.

We will need to figure out volumetrics.

## If No Recalls Triggered: Test Borrower Type

After it's been determined that the item meets no-recalls criteria, there are going to be three kinds of borrowers:

- ILLiad ineligible: we send these people to normal My Account. They will place a non-recalling hold.
- ILLiad eligible, has ILLiad account: we will send these people to a form where they place a hold through ILLiad but maybe in a better interface and with an optional exit to place a hold on Penn State's copy, but you may have to wait.
- ILLiad eligible, no ILLiad account: we will send these people to ILLiad with the data in OpenURL and it will walk them through account creation process. 

ILLiad eligibility is determined by account type -- only PA Borrowers are excluded.

## Sample Records

