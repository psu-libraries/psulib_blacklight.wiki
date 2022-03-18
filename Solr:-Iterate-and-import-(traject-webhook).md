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

1. Index into a new collection 
    1. iterate and import (from the full_extracts directory)
        ```
         bundle exec rake traject:iterate_and_import
        ```
    1. iterate and import (with optional relative path from symphony data)
        ```
         bundle exec rake traject:iterate_and_import['full_extracts_my_cool_test']
        ```

1. Check on traject and check logs
    1. Argo Workflows
       * non-prod: https://argo.dev.k8s.libraries.psu.edu/workflows
       * prod: https://argo.k8s.libraries.psu.edu/workflows

    1. Using Rancher  
       1. Click on the cluster, project and find the pod.  
          The traject pod will be called something like `traject-{{hash}}`
       1. Click on the hamburger menu, and choose View Logs and change Container to main on the bottom left to get the traject logs.

2. Catch up on hourlies, run these rake tasks from the Rails pod (catalog pod)
   1. clear hourlies semaphore 
      ```
      bundle exec rake traject:clear_hourlies
      ```
   2. Run hourlies (into last_incremented_collection)
      ```
      bundle exec rake traject:hourlies
      ```
   3. Run hourlies (into a specified collection)
      ```
      bundle exec rake traject:hourlies['psulib-blacklight_v1']
      ```

3. Flip the collection over 
    ```
    bundle exec rake solr:create_alias 
    ```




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
    1. Visit https://catalog.qa.k8s.libraries.psu.edu/solr and smash in the credentials from above.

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

