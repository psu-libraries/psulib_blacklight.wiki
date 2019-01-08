We will be using Genres for faceting, keyword search, and display in item records. Because of the evolution of genres in MARC data, information about Genre may either be found in the Genre subfield of a regular subject (650) or in a separate field dedicated to Genre (655).

Genres may come from a variety of vocabularies. For the purposes of faceting and display, we'll want to stick to a few major ones. However, for search we might as well include all of them. This could lead to some very strange data being indexed in search. Some genres, particularly in film, are long textual statements. However, if they contain appropriate keywords, then it makes sense to use them.

## Genre Fields

| MARC Field | indicator | subfield | description |
| --- | --- | --- | --- |
| 650 | \*0 | v | |
| 655 | \*0 | a | |
| 655 | \*7 | a | |

## Genre Faceting

## Genre Search

## Genre Display