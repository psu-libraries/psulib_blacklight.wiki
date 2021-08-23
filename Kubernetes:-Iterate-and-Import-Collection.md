#### using qa as an example 
kubens catalog-qa

1.) Get a shell in the catalog deployment pod, and create a new collection (kubectl)

```
kubectl exec -it deployment/catalog-qa -- /bin/bash
source /vault/secrets/config
```

1.) Get a shell in the catalog deployment pod (rancher)
From Rancher, click on the cluster, project, and then find the pod. The Rails pod will be called something like `catalog-qa-{{some_hash}}`


- Create the next version of collection:

  ```
  bundle exec rake solr:create_collection
  ```
- Check the collection name:

  ```
  bundle exec rake solr:last_incremented_collection
  ```

2.) Get a shell in the traject pod, and run traject (kubectl)

```
kubectl exec -it deployment/catalog-qa-traject -- /bin/bash
source /vault/secrets/config
```

2.) Get a shell in the traject pod, and run traject (rancher)
Log into rancher, click on the cluster, project and find the pod. the traject pod will be called something like `catalog-qa-traject-{{hash}}`
Click on the hamburger menu, and choose execute shell. 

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




