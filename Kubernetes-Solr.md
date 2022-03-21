##  Iterate and Import Collection
>  Note: Using qa as an example `kubens catalog-qa`  

1. Get a shell in the catalog deployment pod  
    1. Using `kubectl`

       ```
       kubectl exec -it deployment/catalog-qa -- /bin/bash
       source /vault/secrets/config
       ```

    1. Using Rancher  
       1. Click on the cluster, project, and then find the pod.  
          The Rails pod will be called something like `catalog-qa-{{some_hash}}`

1. Create a new collection

    1. Create the next version of collection:

       ```
       bundle exec rake solr:create_collection
       ```
    1. Check the collection name:

       ```
       bundle exec rake solr:last_incremented_collection
       ```

1. Get a shell in the traject pod
    1. Using `kubectl`
       
       ````
       kubectl exec -it deployment/catalog-qa-traject -- /bin/bash`
       source /vault/secrets/config
       ````

    1. Using Rancher  
       1. Click on the cluster, project and find the pod.  
          The traject pod will be called something like `catalog-qa-traject-{{hash}}`
       1. Click on the hamburger menu, and choose `Execute Shell`.

1. Run traject for indexing  
   using `psulib-blacklight_v5` as the last incremented collection:  
   ```
   bundle exec rake traject:index_async['/data/symphony_data/full_extracts/','psulib-blacklight_v5']
   ```
1. Check the traject logs
   1. Log into rancher, click on the cluster, project and find the pod.  
      The traject pod will be called something like `catalog-qa-traject-{{hash}}`
   1. Click on the hamburger menu, and choose `View Logs`.

1. Check on the status of traject
https://catalog.qa.k8s.libraries.psu.edu/sidekiq

1. Connect to Solr
    1. Get solr credentials 
        1. Using `kubectl`
        
           ```
           kubectl exec deployment/catalog-qa -- env | grep SETTINGS__solr
           ```
        1. Using Rancher  
           ```
           env | grep SETTINGS__solr 
           ```     
    1. Visit https://solr-catalog.qa.k8s.libraries.psu.edu/ and smash in the credentials from above.

1. Flip the collection   
Once the indexing is done, and after any verification takes place -- we can update the alias for the catalog

  ```
  kubectl exec -it deployment/catalog-qa -- /bin/bash
  source /vault/secrets/config
  bundle exec rake solr:create_alias
  ```


## Delete Collection
>  Note: Using qa as an example `kubens catalog-qa`  

1. Get a shell in the catalog deployment pod  
    1. Using `kubectl`

       ```
       kubectl exec -it deployment/catalog-qa -- /bin/bash
       source /vault/secrets/config
       ```

    1. Using Rancher  
       1. Click on the cluster, project, and then find the pod.  
          The Rails pod will be called something like `catalog-qa-{{some_hash}}`
1. Run the cmd to delete a collection
   1. Get solr credentials 
        1. Using `kubectl`
        
           ```
           kubectl exec deployment/catalog-qa -- env | grep SETTINGS__solr
           ```
        1. Using Rancher  
           ```
           env | grep SETTINGS__solr 
           ```     
   2. Replace solr credentials, solr host and collection_name and run
      ```
      curl --user $SETTINGS__solr__username:$SETTINGS__solr__password "$SETTINGS__solr__host/solr/admin/collections?action=DELETE&name=collection_name"
      ```

