Currently The Cat operates based on the data which can be found in the 949t. However, we will be using a combination of data from the record's leader and some 949ts to assign format types to records. We will have a separate indexing parameter for the physical format of the item, such as microfiche, DVD, etc.

## Indexing
| Label | Indexing Logic |
| --- | --- |
| Government Document | `Leader(06) == a` AND <br> `008(28) == (a OR c OR f OR i OR l OR m OR o OR s OR z)` AND <br> `260b OR 264b does NOT contain variations of "University Press"` |
| Journal/Periodical | `Leader(06-07) == (ab OR as)` |
| Book | `Leader(06-07) == ad OR am OR aa` |
| Archives/Manuscripts | `949t == ARCHIVES` OR <br> `Leader(06) == p` OR <br> `Leader(06-07) == (ac OR ta OR tm)` |
| Thesis/Dissertation | `(Leader(06-07) = am AND 008(24-27) includes "m")` OR <br> `502 field present` |
| Musical Score | `Leader(06) == (c OR d)` OR <br> `007(0) == q`|
| Maps, Atlases, Globes | `Leader(06) == (e OR f)` OR <br> `007(0) == (a OR d)`|
| Video | `(Leader(06) == g AND 008(33) == (m OR v))` OR <br> `007(0) == (m OR v)` |
| Audio | `Leader(06) == (i OR j)` OR <br> `007(0) == s` |
| Image | `Leader(06) == k` OR <br> `007(0) == (k OR r)` |
| Kit | `Leader(06) = o` OR <br> `007(0) == o` |
| Newspaper | `Leader(07) == s` AND <br> `008(21) == n` |
| Proceeding/Congress | `Leader(12)` OR <br> `008(29) == 1` |
| Congress | Check `6xx$v` for "Congresses" and variations thereupon (mostly typos). (Note: this format will be dropped after testing against `Proceeding/Congress` to make sure the above rule captures all.) |
| Games/Toys | `Leader(16) == (g OR w)` OR <br> `008(33) == (g OR w)` |
| Instructional Material | `949t == INSTR-MATL` |
| Juvenile Book | `949t = JUVENILEBK` |
| Reporter | `949t == REPORTER` |
| Statute | `949t == STATUTE` |

## Formats and Resources Faceting

This field should continue to display (with updates) in the sidebar faceting of search results. It should be one of the few to display on the front page even before a search term is entered.

## Formats and Resources Fields in Advanced Search

This field should be a dropdown in Advanced Search.

## Formats and Resources Display 
### Search Results View
In search results, display format type icon beside material if no thumbnail image. Do not link.

### Single Item View
Display format as a text field (for now), do not link.

## Icon Matching

Draft is just using FontAwesome. We will replace with whatever we actually use.

| Label | Indexing Logic |
| --- | --- |
| Archives/Manuscripts | https://fontawesome.com/icons/archive |
| Audio | https://fontawesome.com/icons/volume-up |
| Book | https://fontawesome.com/icons/book |
| Games/Toys | maybe something from Chess? https://fontawesome.com/icons?d=gallery&c=chess |
| Government Document | https://fontawesome.com/icons/file-alt |
| Image | https://fontawesome.com/icons/image  |
| Instructional Material | https://fontawesome.com/icons/chalkboard-teacher |
| Journal/Periodical | https://fontawesome.com/icons/book-open |
| Juvenile Book | https://fontawesome.com/icons/book |
| Kit | https://fontawesome.com/icons/microscope |
| Maps, Atlases, Globes | https://fontawesome.com/icons/map |
| Musical Score | https://fontawesome.com/icons/book-open |
| Newspaper | https://fontawesome.com/icons/newspaper |
| Proceeding/Congress | https://fontawesome.com/icons/book-open |
| Reporter | https://fontawesome.com/icons/book |
| Statute | https://fontawesome.com/icons/book |
| Thesis/Dissertation | https://fontawesome.com/icons/graduation-cap |
| Video | https://fontawesome.com/icons/video |