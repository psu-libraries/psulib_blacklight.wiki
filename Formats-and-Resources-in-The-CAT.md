Currently The Cat operates based on the data which can be found in the 949t. However, we will be using a combination of data from the record's leader and some 949ts to assign format types to records. We will have a separate indexing parameter for the physical format of the item, such as microfiche, DVD, etc.

We will need to assess each of traject's parameters and either revise, rewrite, or write a new one for these format types.

| Label | Indexing Logic |
| --- | --- |
| Archives/Manuscripts | Leader(06) == p OR ( Leader(06-07) == ac OR ta OR tm ) OR 949t == ARCHIVES |
| Audio | 007(00) == s OR ( Leader(06) == i OR j ) |
| Book | Leader(06-07) == ad OR am OR aa |
| Games/Toys | ( Leader(16) == g OR w ) OR ( 008(33) == g OR w ) |
| Government Document | 008(28) == a OR c OR f OR i OR l OR m OR o OR s OR z AND Leader(06) == a AND 26x$b does NOT contain variations of "University Press" (this is built into Traject, so we wouldn’t have to add that logic ourselves) |
| Image | ( 007(00) == k OR r ) OR Leader(06) == k  |
| Instructional Material | 949t == INSTR-MATL |
| Journal/Periodical | Leader(06-07) == ab OR as |
| Juvenile Book | 949t = JUVENILEBK |
| Kit | 007(0) == o OR Leader(06) = o |
| Maps, Atlases, Globes | ( 007(0) == a OR d ) OR ( Leader(06) == e OR f ) |
| Musical Score | 007(00) == q OR ( Leader(06) == c OR d ) |
| Newspaper | Leader(07) == s AND 008(21) == n |
