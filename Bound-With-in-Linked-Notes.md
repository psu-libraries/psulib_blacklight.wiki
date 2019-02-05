## Format for Exporting Bound-With Information for Linked Notes

Generated bound-with entries from the catalog dump will use field 591. 

* Subfield `a`: parent title
* Subfield `c`: parent catkey (`949c`)
* Subfield `t`: parent format (`949t`)
* Subfield `n`: parent call number (`949a`)

Will display like:

> Binding Notes: 591a 591c (591t) bound in 591a

[Example](https://blackcat01qa.libraries.psu.edu/catalog/485144) (in [The CAT](https://cat.libraries.psu.edu/uhtbin/cgisirsi/x/0/0/57/5/0?searchdata1=485144%7BCKEY%7D&searchfield1=GENERAL%5ESUBJECT%5EGENERAL%5E%5E&user_id=WEBSERVER)):

````AY67.N5W7 1922-24 c. 1 (MICROFORM) bound in The World almanac and encyclopedia````

When this comes straight from the The CAT, it will be just a `591a`, as `$c` is not valid in The CAT. This will help us differentiate between functional bound-with notes which should be linked to records and other bound-with notes, which should simply be displayed. `591a` are notes, `591ac` are parent binding item.

## Displaying


- When it only contains a subfield `a`:
  - The field should be labeled: **Binding notes**
  - The value is simple multivalued text
- When it includes a subfield `c`:
  - It is assumed a subfield `a` is present
  - It is assumed to be a single item
  - The field should be labeled: **Bound in**
  - The field value is a linked title, where the link takes you to the title the item is bound in.

e.g. **Bound in:** [The high-caste Hindu woman / With introduction by Rachel L. Bodley](https://blackcat01qa.libraries.psu.edu/catalog/355035)

## Indexing

We will not be explicitly indexing or boosting this data, it will be captured in the `all_text_timv`. For example, search "John Holmes" and find the record with "John Holmes" in the binding notes at `/catalog/180271`.