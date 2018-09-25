Solr config is in `/etc` at `/etc/default/solr.in.sh` (`/etc` is where default configs for all applications are often stored)

~~`/var/solr/log4j.properties`~~ `/var/solr/log4j2.xml` determines defaults for logging (as of 7.4)

`Xloggc` is the garbage collection log, so `solr_gc.log` file

slow queries get logged to by default

## Full index performance
*  4gb mem with 2 cores  
   -Xms256M -Xmx512M  
   processing_thread_pool = 1  
   ```
   2018-09-06T13:19:08-04:00  INFO finished Traject::Indexer#process: 7089003 records in 12096.931 seconds; 586.0 records/second overall.
   ```

*  16gb mem with 8 cores   
   -Xms256M -Xmx8G  
   processing_thread_pool = 1  
   ```
   2018-09-11T18:14:30-04:00  INFO finished Traject::Indexer#process: 7089003 records in 6842.517 seconds; 1036.0 records/second overall.
   ```
   processing_thread_pool = 7
   ```
   2018-09-14T12:37:07-04:00  INFO finished Traject::Indexer#process: 7089003 records in 3557.122 seconds; 1992.9 records/second overall
   ```