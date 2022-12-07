Logic to generate an RIS Citation Export for Catalog Records.

## Type Field

Field `TY` contains a controlled list type. We will map from formats, whatever the first format is, for simplicity, using the following map:

```
Archives/Manuscripts = GEN
Article = EJOUR
Audio = SOUND
Book = BOOK
Equipment = GEN
Games/Toys = GEN
Government Document = GOVDOC
Image = GEN
Instructional Material = GEN
Journal/Periodical = JOUR
Juvenile Book = BOOK
Kit = GEN
Maps, Atlases, Globes = MAP
Microfilm/Microfiche = GEN
Musical Score = MUSIC
Newspaper = NEWS
Other = GEN
Proceeding/Congress = CONF
Reporter = GEN
Statute = STAT
Thesis/Dissertation = THES
Video = VIDEO
```

## Title Field

`TI` = `title_245ab_tsim`

## Author Fields

`A1` = `author_tsim`

`A2` = repeat line for `author_addl_tsim`

## Publication Year

`PY` = `pub_date_illiad_ssm`