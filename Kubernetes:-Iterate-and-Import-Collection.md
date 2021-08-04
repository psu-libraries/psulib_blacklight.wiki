#### using qa as an example 
kubens catalog-qa

1.) Get a shell in the catalog deployment pod, and create a new collection

```
kubectl exec -it deployment/catalog-qa -- /bin/bash
source /vault/secrets/config
```
create next version of collection
```
bundle exec rake solr:create_collection
bundle exec rake solr:last_incremented_collection
```

2.) Get a shell in the traject pod, and run traject

```
kubectl exec -it deployment/catalog-qa-traject -- /bin/bash
source /vault/secrets/config
```

```
bundle exec rake traject:index_async['/data/symphony_data/full_extracts/','psulib-blacklight_v5']
```

3.) Check on the status of traject
https://catalog.qa.k8s.libraries.psu.edu/sidekiq

4.) Connect to Solr
Get solr credentials 
```
kubectl exec deployment/catalog-qa -- env | grep SETTINGS__solr
```
Visit https://catalog.qa.k8s.libraries.psu.edu/solr and smash in the credentials from above.


5.) Flip the collection 
Once the indexing is done, and after any verification takes place -- we can update the alias for the catalog

```
kubectl exec -it deployment/catalog-qa -- /bin/bash
source /vault/secrets/config
bundle exec rake solr:create_alias
```




