Solr config is in `/etc` at `/etc/default/solr.in.sh` (`/etc` is where default configs for all applications are often stored)

~~`/var/solr/log4j.properties`~~ `/var/solr/log4j2.xml` determines defaults for logging (as of 7.4)

`Xloggc` is the garbage collection log, so `solr_gc.log` file

slow queries get logged to by default
