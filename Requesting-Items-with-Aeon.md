Some materials managed within Special Collections must be requested through Aeon, rather than through our current system. This is done at the item level for things like archival/manuscript collections and other materials which can only be used in the Special Collections Library's reading room.

Instead of displaying "I want it," we should display links per item to request the material be held in the SCL reading room.

Example of materials which need to be requested through Aeon, the _Journal of Archival Organization_ catkey: c2347715

See the [holds and ILL page](https://github.com/psu-libraries/psulib_blacklight/wiki/Holds-and-ILL) for other ways to request material. This may eventually be connected with [My Account](https://github.com/psu-libraries/psulib_blacklight/wiki/My-Account-Components) but that's not an initial release requirement.

## Request Archival Materials Using Aeon

* If the item is in library `UP-SPECCOL`, add a link to "Request Material" to each item. (leave current location text too). e.g. https://cat.libraries.psu.edu/uhtbin/cgisirsi/x/0/0/57/5/0?searchdata1=22076422%7BCKEY%7D&searchfield1=GENERAL%5ESUBJECT%5EGENERAL%5E%5E&user_id=WEBSERVER 
* If the item currentLocationID is `ARKTHESES` or `AH-X-TRANS`, keep current linking (note -- I don't know if these two have overlaps, it's possible there are no ARKTHESES or AH-X-TRANS in UP-SPECCOL?)

### Aeon mappings for Archival Materials:
- ReferenceNumber: catkey
- ItemTitle: 245ab title
- ItemAuthor: personal, corporate, or meeting author (1xx, not 7xx)
- Location: currentLocationID mapped
- ItemEdition: edition_display_ssm
- Call Number: CallInfo/callNumber
- ItemPublisher: publisher (260b:264|*1|b)
- ItemDate: 260c:264|*1|c
- ItemNumber: ItemInfo/itemID (which is the Barcode)
- ItemInfo1: restrictions_access_note_ssm
- Genre: see below
- Value: see below
- **(new)** Sub-location: We will want to add the 799a field(s) if it exists. This would only be 799a, it may repeat. We can either index this in Traject or pull directly from WebServices using: https://cat.libraries.psu.edu:9443/symwsbc/rest/standard/lookupTitleInfo?clientID=BCPAC&titleID=107&includeAvailabilityInfo=true&includeItemInfo=true&includeBoundTogether=true&marcEntryID=799 (downside would be changing the webservices call to add that field and parse the resulting XML). Thanks, Maryam for the additional option! Updated the Rare Book sample below with it -- note, I put a `;` between repeating 799as.

Genre & Value logic:

```
If itemTypeID == ARCHIVES
    Genre = ARCHIVES && Value=GenericRequestManuscript
else
    Genre = BOOK && Value=GenericRequestMonograph
```

### Sample Aeon URLs for archival materials

Sample Aeon URL for archival materials:  
https://aeon.libraries.psu.edu/RemoteAuth/aeon.dll?Action=10&Form=20&Value=GenericRequestManuscript&ReferenceNumber=7296262&Genre=ARCHIVES&ItemTitle=Pennsylvania%20State%20University%2C%20Intercollegiate%20Athletics%2C%20Women%27s%20Ice%20Hockey%20records%2C%201998-2013&ItemAuthor=Pennsylvania%20State%20University.%20Intercollegiate%20Athletics.&Location=Special%20Collections%2C%20104%20Paterno&SubLocation=&ItemNumber=000074151295&ItemEdition=&CallNumber=8488%20box01%20GST%2FAK%2F2.01&ItemPublisher=&ItemDate=&ItemInfo1=Unrestricted%20access.

Hidden fields view:
  ```
  <input type="hidden" name="AeonForm" value="GenericRequestManuscript">
  <input type="hidden" name="Username" value="rkt6@psu.edu">
  <input type="hidden" name="SessionID" value="F160407952U">
  <input type="hidden" name="TransactionLink" value="">
  <input type="hidden" name="ReferenceNumber" value="7296262">
  <input type="hidden" name="ItemNumber" value="000074151295">
  <input type="hidden" name="RequestType" value="Loan">
  <input type="hidden" name="DocumentType" value="Manuscript">
  <input type="hidden" name="SubLocation" value="">
  <input type="hidden" name="FormValidationOverride" value="AllRequests">
  <input type="hidden" name="SkipFieldLengthValidation" value="yes">
  ```

Sample Aeon URL for Journal stored in SCL (note Genre is Book):  
https://aeon.libraries.psu.edu/RemoteAuth/aeon.dll?Action=10&Form=20&value=GenericRequestMonograph&ReferenceNumber=1290324&Genre=BOOK&ItemTitle=The%20American%20archivist&ItemAuthor=&Location=Univ.%20Archives%2C%201st%20Floor%20Paterno&SubLocation=&ItemNumber=000074190393&ItemEdition=&CallNumber=CD3020.A45%20v.73%20no.2%202010&ItemPublisher=Society%20of%20American%20Archivists.&ItemDate=&ItemInfo1=

Hidden fields view:
  ```
  <input type="hidden" name="AeonForm" value="GenericRequestMonograph">
  <input type="hidden" name="Username" value="bzk60@psu.edu">
  <input type="hidden" name="SessionID" value="U191355892B">
  <input type="hidden" name="TransactionLink" value="">
  <input type="hidden" name="ReferenceNumber" value="1290324">
  <input type="hidden" name="ItemNumber" value="000074190393">
  <input type="hidden" name="ItemInfo1" value="">
  <input type="hidden" name="RequestType" value="Loan">
  <input type="hidden" name="DocumentType" value="Monograph">
  <input type="hidden" name="SkipFieldLengthValidation" value="yes">
  <input type="hidden" name="SubLocation" value="">
  ```

Sample Aeon URL for Rare Book:  
https://aeon.libraries.psu.edu/RemoteAuth/aeon.dll?Action=10&Form=30&ReferenceNumber=107%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20&Genre=BOOK&Location=Rare%20Books%20%26%20Mss%2C%201st%20Floor%20Paterno%2C%20American%20Lit.%20Coll.&ItemNumber=000021534850%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20&CallNumber=AP2.O354%201870%2F71&ItemTitle=The%20Christmas%20locket&ItemAuthor=&ItemEdition=&ItemPublisher=Roberts%20brothers%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20&ItemPlace=Boston&ItemDate=1870-&SubLocation=Christmas%3B%20Nathaniel%20Hawthorne&ItemInfo1=

Hidden fields view:
  ```
<input type="hidden" name="AeonForm" value="GenericRequestMonograph">
<input type="hidden" name="Username" value="rkt6@psu.edu">
<input type="hidden" name="SessionID" value="V104544412Q">
<input type="hidden" name="TransactionLink" value="">
<input type="hidden" name="ReferenceNumber" value="107">
<input type="hidden" name="ItemNumber" value="000021534850">
<input type="hidden" name="ItemInfo1" value="">
<input type="hidden" name="RequestType" value="Loan">
<input type="hidden" name="DocumentType" value="Monograph">
<input type="hidden" name="SkipFieldLengthValidation" value="yes">
<input type="hidden" name="SubLocation" value="Christmas; Nathaniel Hawthorne">
  ```

Sample Aeon URL for Rare Book "Stored Offsite":  
https://aeon.libraries.psu.edu/RemoteAuth/aeon.dll?Action=10&Form=20&value=GenericRequestMonograph&ReferenceNumber=844994&Genre=BOOK&ItemTitle=Piety%20and%20arms%20%3A%20a%20sermon%2C%20preached%20at%20the%20request%20of%20the%20Ancient%20and%20honourable%20artillery%20company%2C%20in%20Boston%2C%20June%203%2C%201799%3B%20the%20anniversary%20of%20their%20election%20of%20officers&ItemAuthor=Emerson%2C%20William%2C%201769-1811.&Location=Stored%20offsite.%20Ask%20at%20Special%20Collections%2C%20104%20Paterno&SubLocation=&ItemNumber=000014540790&ItemEdition=&CallNumber=UA258.A42%201799&ItemPublisher=Printed%20by%20Manning%20%26amp%3B%20Loring%2C&ItemDate=1799.&ItemInfo1=

Hidden fields view:
  ```
  <input type="hidden" name="AeonForm" value="GenericRequestMonograph">
  <input type="hidden" name="Username" value="rkt6@psu.edu">
  <input type="hidden" name="SessionID" value="F160407952U">
  <input type="hidden" name="TransactionLink" value="">
  <input type="hidden" name="ReferenceNumber" value="844994">
  <input type="hidden" name="ItemNumber" value="000014540790">
  <input type="hidden" name="ItemInfo1" value="">
  <input type="hidden" name="RequestType" value="Loan">
  <input type="hidden" name="DocumentType" value="Monograph">
  <input type="hidden" name="SkipFieldLengthValidation" value="yes">
  <input type="hidden" name="SubLocation" value="">
  ```

## Request Digitization of Archival Thesis

We don't lend Archival Theses, so we include links which sends the user to a digitization request in Illiad or to request in Aeon to use the item in Special Collections. 

If `currentLocationID` of an individual item is `ARKTHESES` or `AH-X-TRANS`, display the following links:

- Request Scan - Penn State Users  
https://psu-illiad-oclc-org.ezaccess.libraries.psu.edu/illiad/upm/illiad.dll/OpenURL?Action=10&Form=20&Genre=GenericRequestThesisDigitization&title=Ecology%20of%20the%20wild-trapped%20and%20transplanted%20ring-necked%20pheasant%20near%20Centre%20Hall%2C%20Pennsylvania&aulast=Myers%2C%20James%20E.&callno=Thesis%201968mMyers%2CJE&rfr_id=info%3Asid%2Ftest-cat.libraries.psu.edu&date=1968.
- Request Scan - Guest  
https://psu.illiad.oclc.org/illiad/upm/lending/lendinglogon.html
- View in Special Collections  
https://aeon.libraries.psu.edu/Logon/?Action=10&Form=30&ReferenceNumber=123730&Genre=BOOK&ItemTitle=Ecology%20of%20the%20wild-trapped%20and%20transplanted%20ring-necked%20pheasant%20near%20Centre%20Hall%2C%20Pennsylvania&ItemAuthor=Myers%2C%20James%20E.&Location=Archival%20Thesis&SubLocation=&ItemNumber=000052322808&ItemEdition=&CallNumber=Thesis%201968mMyers%2CJE&ItemPublisher=%5Bpublisher%20not%20identified%5D%2C&ItemDate=1968.&ItemVolume=Thesis%201968mMyers%2CJE&ItemInfo1=

### Aeon mappings for Archival Theses:

- ReferenceNumber: catkey
- Genre: If itemTypeID == ARCHIVES then Genre = ARCHIVES, else Genre = BOOK.
- ItemTitle: 245ab title (title_245ab_tsim)
- ItemAuthor: personal, corporate, or meeting author (1xx, not 7xx)
- Location: currentLocationID mapped
- ItemEdition: edition_display_ssm
- Call Number: CallInfo/callNumber
- ItemPublisher: publisher (260b:264|*1|b)
- ItemDate: 260c:264|*1|c
- ItemNumber: ItemInfo/itemID (which is the Barcode)
- ItemInfo1: restrictions_access_note_ssm (will mostly be blank)

(see [Publication Info for Illiad and Aeon](https://github.com/psu-libraries/psulib_blacklight/wiki/Publication-Info-Fields-Index-and-Display#publication-info-for-illiad-and-aeon) for specialized indexing)