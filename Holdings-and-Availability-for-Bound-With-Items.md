In order to get Bound-With records, the parameter: `&includeBoundTogether=true` must be added to a WebServices call. Expected results:

* If there are no bound-withs, the response will simply end with: `<numberOfBoundwithLinks>0</numberOfBoundwithLinks>`
* If there are bound-withs, the field will contain the number of parents to expect.

The field should be tested to determine whether bound-withs need to be processed.

## Identifying Parent Items

In Holdings and Availability for bound-withs, all we need to display is the parent record's holdings/availability. We should also display the parent's title, so that the patron can verify they've found the correct book on the shelf. This is an example of how a simple bound-with looks in the current cat: https://cat.libraries.psu.edu/uhtbin/cgisirsi/x/0/0/57/5/0?searchdata1=1006921%7BCKEY%7D&searchfield1=GENERAL%5ESUBJECT%5EGENERAL%5E%5E&user_id=WEBSERVER Below the availability item, it displays the text: `(Bound in: Decennial census data for selected health occupation : United States 1980 / G. Gloria Kapantais./Kapantais, Gloria Hollis. )`