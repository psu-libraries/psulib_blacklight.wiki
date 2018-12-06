## Format for Exporting Bound-With Information for Linked Notes

Maryam's script to export faux bound-with fields from the catalog will use field 591. Subfield a will contain the display title of the `parent object`. Subfield c will contain the catkey of the `parent object`. For example:

```The high-caste Hindu woman / With introduction by Rachel L. Bodley$c355035```

When this comes straight from the The CAT, it will be just a 591a, as $c is not valid in The CAT. This will help us differentiate between functional bound-with notes which should be linked to records and other bound-with notes, which should simply be displayed.

## Displaying

The field should be labeled: **Bound in**

- When it only contains a subfield a:
  - then display the text of the field
- When it includes a subfield c:
  - then display the text of the subfield a linked to the catkey contained in the subfield c.

e.g. **Bound in:** [The high-caste Hindu woman / With introduction by Rachel L. Bodley](https://blackcat01qa.libraries.psu.edu/catalog/355035)

## Indexing

This may mean we need to test for the existence of a subfield c when indexing and index into two different fields based on its occurrence. We need to avoid mixing subfield a from one field with subfield c from another. This may also be very smooth in Blacklight, just a test we need to do on a record with an existing 591 and a generated 591. Maryam will identify a catkey.
