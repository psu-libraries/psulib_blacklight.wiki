In order to get Bound-With records, the parameter: `&includeBoundTogether=true` must be added to a WebServices call. Expected results:

* If there are no bound-withs, the response will simply end with: `<numberOfBoundwithLinks>0</numberOfBoundwithLinks>`
* If there are bound-withs, the field will contain the number of parents to expect.

The field should be tested to determine whether bound-withs need to be processed.

## Identifying Parent Items

In Holdings and Availability for bound-withs, all we need to display is the parent record's holdings/availability. We should also display the parent's title, so that the patron can verify they've found the correct book on the shelf. This is an example of how a simple bound-with looks in the current cat: https://cat.libraries.psu.edu/uhtbin/cgisirsi/x/0/0/57/5/0?searchdata1=1006921%7BCKEY%7D&searchfield1=GENERAL%5ESUBJECT%5EGENERAL%5E%5E&user_id=WEBSERVER Below the availability item, it displays the text: `(Bound in: Decennial census data for selected health occupation : United States 1980 / G. Gloria Kapantais./Kapantais, Gloria Hollis. )`

All parent items will have the field `<linkedAsParent>true</linkedAsParent>` and all non-parent items will have `<linkedAsParent>false</linkedAsParent>`. The following is an example of the BoundwithLinkInfo response:

```
<BoundwithLinkInfo>
  <linkedAsParent>true</linkedAsParent>
  <callNumber>HE 20.6209:14/31-14/34</callNumber>
  <libraryID>UP-PAT</libraryID>
  <itemID>000015871787</itemID>
  <linkedTitle>
      <titleID>1006984</titleID>
      <title>Decennial census data for selected health occupation : United States
          1980</title>
      <author>Kapantais, Gloria Hollis.</author>
      <yearOfPublication>1985</yearOfPublication>
      <copiesOnOrder>0</copiesOnOrder>
      <ISBN>0840603185</ISBN>
      <SICI/>
      <UPC/>
      <url>http://www.cdc.gov/nchs/data/series/sr_14/sr14_031.pdf</url>
  </linkedTitle>
</BoundwithLinkInfo>
```

### When the Record is _for_ the Parent

In some cases, the record will be _for_ the parent item. `c1006984` is only a parent. `c2679972` is both a parent and a child. Therefore, a test must be added to avoid recursion. If the `BoundwithLinkInfo/linkedTitle/titleID` is the same as `TitleInfo/titleID`, then that particular linkedTitle should be skipped. If it is the only linkedTitle where linkedAsParent == true, then no more processing need be done. However, some may be both parents and children, e.g. `c2679972`.

## Processing Logic Draft

```
IF numberOfBoundwithLinks > 0
  THEN for each BoundwithLinkInfo
    IF linkedAsParent == true AND BoundwithLinkInfo/linkedTitle/titleID != TitleInfo/titleID
      store/compile linkedTitle/title, linkedTitle/author, linkedTitle/yearOfPublication for displaying "bound in" statement.
      store call number
      store libraryID
      retrieve make WebServices Call titleID
      find ItemInfo WHERE BoundwithLinkInfo/ItemID == TitleInfo/CallInfo/ItemInfo/itenID
      retrieve values for: itemTypeID, currentLocationID
      display holding/availability statement
  ELSE do not attempt to process bound-withs

```