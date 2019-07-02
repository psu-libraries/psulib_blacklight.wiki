In order to get Bound-With records, the parameter: `&includeBoundTogether=true` must be added to a WebServices call. Expected results:

* If there are no bound-withs, the response will simply end with: `<numberOfBoundwithLinks>0</numberOfBoundwithLinks>`
* If there are bound-withs, the field will contain the number of parents to expect.

The field should be tested to determine whether bound-withs need to be processed.

## Identifying Parent Items

In Holdings and Availability for bound-withs, all we need to display is the parent record's holdings/availability. 