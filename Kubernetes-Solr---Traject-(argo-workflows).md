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

1. Create a new collection / Start Traject 

    1. Create and get the next version of collection:

       ```
       bundle exec rake solr:create_collection
       export collection=$(bundle exec rake solr:last_incremented_collection)
       ```

    1. Index into the next collection 
       
       ````
       curl -X POST $TRAJECT_WEBHOOK_URL/traject -d "{\"collection\":\"${collection}\"}"
       ````

1. Check the Status of the traject job
   * Non-Prod: https://argo.dev.k8s.libraries.psu.edu/workflows
   * Prod: https://argo.k8s.libraries.psu.edu/workflows

   After the job succeeds they get archived 
      * Non-Prod: https://argo.dev.k8s.libraries.psu.edu/archived-workflows
      * Prod: https://argo.k8s.libraries.psu.edu/archived-workflows
 
1. Check the traject logs
   1. Log into rancher, click on the cluster, project and find the pod.  
      The traject pod will be called something like `traject-{{hash}}`
   1. Click on the hamburger menu, and choose `View Logs`.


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

1. Catch up on hourlies
Once the collection is flipped we can clear the hourlies semaphore, and re-run them to catch up 
  ```
  curl -X POST $TRAJECT_WEBHOOK_URL/rake '{"command":"traject:clear_hourlies"}'
  curl -X POST $TRAJECT_WEBHOOK_URL/hourlies -d {}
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

